# AGENTS instructions for `packer-aws-windows-openssh`

This repository builds AWS Windows Server 2022 and 2025 AMIs with OpenSSH pre-installed, using Packer and PowerShell provisioning scripts. The project is designed for automation and reproducibility, with a focus on modern Windows Server images and streamlined SSH access.

## Architecture Overview

- **Packer Templates**: Two HCL2 templates hold the build logic: [`aws-windows-ssh-2022.pkr.hcl`](./aws-windows-ssh-2022.pkr.hcl) (Windows Server 2022, AMI names `windows-base-2022-*`) and [`aws-windows-ssh-2025.pkr.hcl`](./aws-windows-ssh-2025.pkr.hcl) (Windows Server 2025, AMI names `windows-base-2025-*`). They must stay identical apart from comments and the `ami_name_prefix`, `image_name`, and `source_ami_name` defaults; `tests/Templates.Tests.ps1` enforces this, so change both together. Packer loads every `*.pkr.hcl` in a directory, so always pass the template file name (`packer init aws-windows-ssh-2022.pkr.hcl`), never `.`. The 2025 AMIs boot in UEFI mode and support Nitro instance types only (all the spot types and `TEST_INSTANCE_TYPE` qualify). Each template defines:
  - The base Windows Server AMI (auto-discovered via filters), chosen by the `source_ami_owner` (default `amazon`), `source_ami_name` (default `Windows_Server-<version>-English-Full-Base-*`), and `source_ami_purpose` (default empty: no tag filter) variables. CI sets `source_ami_owner=self`, `source_ami_name=encrypted-Windows_Server-<version>-English-Full-Base-*`, and `source_ami_purpose=encrypted-base-ami` to build from the encrypted copy maintained by `refresh-base-ami.yml`, which keeps the AMI snapshot incremental. The `Purpose` tag filter matters because the CI role can create images with any name but can't set the `Purpose` tag, so a pull request can't plant a base image that matches by name alone
  - `temporary_security_group_source_public_ip = true` restricts the build instance's temporary SSH security group to the public IP of the host running Packer (instead of `0.0.0.0/0`)
  - Spot instance usage for cost efficiency (c8i/c8a/c7i/c7a/c6i/c6a/m8i/m8a/m7i/m7a/m6i/m6a instance types) with `spot_allocation_strategy = "price-capacity-optimized"` to reduce mid-build spot interruptions
  - SSH as the communicator, with OpenSSH installed via provisioning
  - IMDSv2 enforcement via `metadata_options` block (`http_tokens = "required"`) on the build instance, and `imds_support = "v2.0"` so instances launched from the AMI require IMDSv2 by default
  - 100GB gp3 root volume (vs 30GB default) via `launch_block_device_mappings` for adequate disk space and performance, with `encrypted = true` so the build volume, AMI, and snapshots are encrypted with the default `aws/ebs` key (no `encrypt_boot` copy step; note `aws/ebs`-encrypted AMIs cannot be shared cross-account). Because the base AMI is unencrypted, the encrypted volume's snapshot is a full copy rather than incremental, so AMI creation takes ~30+ minutes; `aws_polling` (30s × 120 = 60 minutes) raises Packer's default 30-minute AMI wait
  - Fast Launch configurable via `enable_fast_launch` variable (default: enabled)
  - `workflow_run_id` variable (passed as `PKR_VAR_workflow_run_id` from CI) applied via `run_tags` (which Packer also applies to its temporary `packer_*` security group and key pair), `run_volume_tags`, `spot_tags`, `tags`, and `snapshot_tags` to enable tag-based orphan cleanup on workflow cancellation
  - Optional `iam_instance_profile` variable (default empty: no profile) for debugging failed builds with SSM Session Manager; see "Debugging a failed build" in `README.md` and the `iam/build-instance-*.json` files. CI does not set it, and the CI role deliberately has no `iam:PassRole`
  - Manifest post-processor that outputs AMI IDs to `packer-manifest.json` for CI/CD automation

- **Provisioning Scripts**: All provisioning logic is in [`files/`](./files/), shared by both templates:
  - [`SetupSsh.ps1`](./files/SetupSsh.ps1): Runs as EC2Launch v2 user data (so its output only reaches `Output.tmp`/`Err.tmp` under the SYSTEM profile's temp folder, never Packer), and records a transcript to `C:\ProgramData\Amazon\EC2Launch\log\SetupSsh-transcript.log` (native command output is piped to `Write-Output` so the transcript captures it). Installs and configures OpenSSH (`Add-WindowsCapability` installs it on 2022; 2025 ships it installed but not enabled, so there the call is a no-op and `Set-Service`/`Start-Service` enable it), disables password and keyboard-interactive authentication (`PasswordAuthentication`, `KbdInteractiveAuthentication`, and `ChallengeResponseAuthentication` set to `no`, since older Windows OpenSSH re-enables keyboard-interactive via `ChallengeResponseAuthentication`; prepended to `sshd_config` as ASCII), ensures the `OpenSSH-Server-In-TCP` firewall rule exists and always enables it for every profile with `Set-NetFirewallRule -Enabled True -Profile Any` (2025 ships the rule with the OS, possibly disabled), and schedules a task to fetch the SSH key from EC2 metadata using IMDSv2 (retrieves a session token with 5-minute TTL via `PUT /latest/api/token`, then uses token to fetch SSH key).
  - [`PrepareImage.ps1`](./files/PrepareImage.ps1): Cleans up SSH keys with retry logic (5 attempts with 5-second delays to handle file locks, failing the build if the file still can't be deleted), removes the build-time SSH host keys (`ssh_host_*`) so each launched instance generates unique host keys on first sshd start, removes the `SetupSsh.ps1` transcript (non-fatal if it can't) so it isn't baked into the AMI, ensures scheduled tasks are enabled, and runs Sysprep via EC2Launch. The `PrepareImage.ps1` provisioner accepts `valid_exit_codes = [0, 2300218]`, since `ec2launch sysprep` shuts down the instance and drops the SSH connection before the script can return a normal exit code; Packer surfaces this disconnect as exit code `2300218`, which is treated as success.

- **CI/CD**: GitHub Actions workflows in [`.github/workflows/`](./.github/workflows/):
  - [`build-and-test-ami-2022.yml`](./.github/workflows/build-and-test-ami-2022.yml) and [`build-and-test-ami-2025.yml`](./.github/workflows/build-and-test-ami-2025.yml): Small caller workflows, one per template, that run on pull requests and pushes to `main`. Each sets its own path filters, `concurrency` group, and the Dependabot skip, grants `id-token: write` and `contents: read`, and calls the reusable workflow below with the `$/.github/workflows/build-and-test-ami.yml` self-repository syntax (same repository, same commit), passing its template, `windows_version`, and the `AWS_ROLE_ARN` secret (explicitly, not `secrets: inherit`) to the reusable workflow below. They are separate workflows rather than a matrix because each workflow run has its own `run_id`: with a matrix, both legs would share one `WorkflowRunId` and the first leg's Orphan Sweep would delete the other leg's build instance and AMI. OIDC tokens from the reusable workflow carry the caller's subject, so the trust policy needs no change.
  - [`build-and-test-ami.yml`](./.github/workflows/build-and-test-ami.yml): Reusable (`workflow_call`) end-to-end build and test of one template, with inputs `template` and `windows_version`:
    - Checks that an encrypted base AMI for that version (`Purpose=encrypted-base-ami`, filtered by the `encrypted-Windows_Server-<version>-English-Full-Base-*` name since every version's copies share the tag) exists, failing with instructions to run `refresh-base-ami.yml` if not, and warns if it's a copy of an older Amazon AMI than the latest
    - Validates and builds AMIs using Packer preinstalled on the runner image (not pinned; `hashicorp/setup-packer` isn't used because its `api.releases.hashicorp.com` lookups intermittently fail with 504s), recording the Packer, `packer-plugin-amazon`, and runner image versions in a notice annotation and the job summary; plugins aren't cached, since `packer init` doesn't upgrade an installed plugin, so a cache would freeze `packer-plugin-amazon` at whatever version was first cached; CI builds pass `-var "enable_fast_launch=false"` to skip Fast Launch AMI pre-provisioning overhead
    - All Packer and workflow-created AWS resources are tagged `WorkflowRunId=${{ github.run_id }}` to enable safe cancellation
    - Launches test instances (`TEST_INSTANCE_TYPE`, currently `m7i-flex.large`) from the built AMI in a temporary security group that only allows SSH from the runner's public IP, trying each subnet in an AZ that offers that type (looked up with `describe-instance-type-offerings`) in turn if launch fails with `InsufficientInstanceCapacity`; waits for `instance-status-ok` (OS health checks) before attempting SSH, reducing retry flakiness
    - Verifies all AMI snapshots are encrypted, and that the AMI's `BootMode` matches Amazon's latest base AMI for that version (`uefi` for 2025, unset for 2022)
    - Verifies the test instance runs the expected Windows Server version (`Win32_OperatingSystem` caption), and logs the `sshd.exe` version and `sshd -T` effective configuration (diagnostic only, `continue-on-error`, since the `SetupSsh.ps1` transcript isn't kept in the AMI)
    - Tests SSH connectivity with automatic retry logic (45 attempts, 10-second intervals and a 10-second connect timeout, up to ~15 minutes)
    - Verifies sshd only offers public key authentication
    - Verifies only `SYSTEM` and `Administrators` can modify `C:\ProgramData\ssh` and `download-key.ps1` (the check runs as a base64 `-EncodedCommand` to avoid quoting PowerShell through ssh)
    - **Validates IMDSv2 enforcement**: Verifies that IMDSv1 is rejected with HTTP 401 (any other error fails the test) and IMDSv2 works correctly; the test instance is launched without `--metadata-options` so this exercises the AMI's `imds_support` default
    - Automatically cleans up all test resources via granular `if: always()` steps plus a final **Orphan Sweep** step that queries by `WorkflowRunId` tag, ensuring cleanup even on mid-build cancellation
    - Uses AWS OIDC authentication (no static credentials required); `PACKER_GITHUB_API_TOKEN` (the workflow's `GITHUB_TOKEN`, used to avoid GitHub API rate limits when installing plugins) is set only on the `packer init` step
    - **Note**: Dependabot PRs are skipped (caller job condition: `if: github.actor != 'dependabot[bot]'`) because they lack access to AWS credentials by default. This is expected behavior for security reasons.
    - **Path filtering**: Each caller only triggers on changes to its own template, `files/**`, the reusable workflow, or the caller itself, so a change to one template builds only that version (about 20–30 minutes each), while a change to `files/**` or the reusable workflow builds both. PRs that only modify docs, tests, or other workflows do not trigger these expensive workflows.
  - [`test.yml`](./.github/workflows/test.yml): Runs Pester unit tests for PowerShell scripts on `windows-latest`. Pester module is cached; install is skipped on cache hit to avoid PSGallery dependency. Emits JUnit XML and publishes a **Pester Tests** GitHub Check via `dorny/test-reporter`. Triggers on PRs that change a `*.pkr.hcl` template (for the template sync test), `files/**`, `tests/**`, or the workflow file, and also on pushes to `main` that change a template, `files/**`, or `tests/**`.
  - [`PSScriptAnalyzer.yml`](./.github/workflows/PSScriptAnalyzer.yml): Lints every `*.ps1` in the repository (provisioning scripts, Pester tests, and `scripts/`) on pull requests and pushes to `main` that change a `.ps1` file, `PSScriptAnalyzerSettings.psd1`, or the workflow file itself. It runs [`scripts/Invoke-PSScriptAnalyzer.ps1`](./scripts/Invoke-PSScriptAnalyzer.ps1), which pins PSScriptAnalyzer 1.25.0 (preinstalled on `ubuntu-latest`, installed via `Install-PSResource` only if missing), applies the shared [`PSScriptAnalyzerSettings.psd1`](./PSScriptAnalyzerSettings.psd1) (Error and Warning severities), emits each finding as a GitHub annotation so it shows inline on the PR diff, and fails on any finding.
  - [`markdownlint.yml`](./.github/workflows/markdownlint.yml): Lints Markdown files on pull requests and pushes to `main` that change `**/*.md` or the workflow file itself.
  - [`cleanup-orphans.yml`](./.github/workflows/cleanup-orphans.yml): Daily scheduled (and manual `workflow_dispatch`, dry run by default) fallback cleanup for `build-and-test-ami-2022.yml` and `build-and-test-ami-2025.yml` runs whose own cleanup never ran (runner lost, job timeout, forced cancellation). Deletes instances, AMIs and snapshots, detached volumes, launch templates, security groups, and key pairs tagged `WorkflowRunId` only when the GitHub API reports that run as `completed`; if the run can't be found, only resources older than 24 hours are deleted. Resources with an empty `WorkflowRunId` (local builds) are never touched; a non-empty value that isn't a numeric run ID has no run to look up, so it gets the same 24-hour rule (the tag is the last column of each row, so a `|` in its value can't shift the creation time). Instances are terminated one at a time, because `TerminateInstances` fails the whole request if any instance has termination protection, which the CI role can't remove (it has no `ec2:ModifyInstanceAttribute`). A failed delete doesn't stop the others; the job fails at the end, so the `alert` job opens an issue and the resource can be removed by hand. Uses the same `AWS_ROLE_ARN` OIDC role plus `actions: read`. A separate `keepalive` job (`actions: write` only, no AWS access, and on every run including dry runs) re-enables `cleanup-orphans.yml` and `refresh-base-ami.yml` through the API, because GitHub disables scheduled workflows in public repositories after 60 days without repository activity. Add any new scheduled workflow to its list; to keep a workflow disabled by hand, remove it from the list too, or the next run re-enables it. A final `alert` job (which also covers `keepalive` failures) calls the shared [`scheduled-failure-issue.yml`](https://github.com/chorrell/workflows#scheduled-failure-issue) workflow from `chorrell/workflows` (`issues: write`), so a failed scheduled run opens a `Scheduled run failing: Cleanup Orphaned AMI Build Resources` issue assigned to the owner, and the next scheduled run that succeeds closes it.
  - [`refresh-base-ami.yml`](./.github/workflows/refresh-base-ami.yml): Weekly scheduled (and manual) job that runs a matrix over Windows Server `2022` and `2025` (`fail-fast: false`). Each leg copies the latest Amazon `Windows_Server-<version>-English-Full-Base-*` AMI into the account as an encrypted AMI (`aws/ebs` key) named `encrypted-<source name>` and tagged `Purpose=encrypted-base-ami`, `SourceAmiId`, and `SourceAmiName`, skipping the copy if one already exists for the current source AMI, then keeps the newest 2 copies of that version (pruning filters by the `encrypted-Windows_Server-<version>-*` name, since the tags don't record the version). Uses a separate `AWS_BASE_AMI_ROLE_ARN` role that trusts only `main` and is the only role with `ec2:CopyImage` (IAM can't reliably restrict `CopyImage` to Amazon-owned sources, so the CI role must not have it). Base AMIs deliberately have no `WorkflowRunId` tag so the orphan cleanups never delete them. Like `cleanup-orphans.yml`, it ends with an `alert` job that opens a `Scheduled run failing: Refresh Encrypted Base AMI` issue when a scheduled run fails (either matrix leg) and closes it on the next scheduled success.

## Developer Workflows

- **Run Tests Locally**:
  PowerShell scripts are validated with Pester unit tests. To run tests:

  ```sh
  # Install Pester (if not already installed)
  pwsh -Command "Install-Module -Name Pester -Force -SkipPublisherCheck"

  # Run all tests
  pwsh -Command "Invoke-Pester -Path './tests' -Output Detailed"
  ```

- **Build the AMI**:
  1. Set AWS credentials in your environment (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`).
  2. Initialize Packer plugins:

     ```sh
     packer init aws-windows-ssh-2022.pkr.hcl
     ```

  3. Build the image (use `aws-windows-ssh-2025.pkr.hcl` for Windows Server 2025 in both steps; never `.`, since the two templates' definitions collide):

     ```sh
     packer build aws-windows-ssh-2022.pkr.hcl
     ```

- **CI/CD Setup** (for GitHub Actions):
  - Configure AWS OIDC authentication following [`.github/workflows/AWS_OIDC_SETUP.md`](./.github/workflows/AWS_OIDC_SETUP.md)
    - **Important**: The OIDC trust policy ([`iam/github-actions-trust-policy.json`](./iam/github-actions-trust-policy.json)) only accepts the `repo:ORG/REPO:ref:refs/heads/main` and `repo:ORG/REPO:pull_request` subjects (no wildcard), so forks, other repositories, and other branches can't assume the role.
    - **Least privilege**: The permissions policy ([`iam/github-actions-policy.json`](./iam/github-actions-policy.json)) requires a non-empty `WorkflowRunId` tag on resources the role creates (tag on create) and on existing resources it modifies or deletes, limits `RunInstances` to Amazon-owned, workflow-tagged, or `Purpose=encrypted-base-ami` images and to the instance types in the templates' `spot_instance_types` plus `TEST_INSTANCE_TYPE` (change the `LaunchTaggedInstances` statement with them), requires the `WorkflowRunId` request tag on images that `CreateImage` creates, denies the `Purpose`, `SourceAmiId`, and `SourceAmiName` tag keys in every `CreateTags` call (so the role can't forge an encrypted base AMI), and grants no volume create/attach, snapshot attribute, or KMS permissions. Any new workflow step that creates an AWS resource must tag it with `WorkflowRunId` via `--tag-specifications` at creation, not with a later `create-tags` call. Keep the policy in sync with the actions the workflows use (CloudTrail `Username=GitHubActions` shows them).
  - Set up `AWS_ROLE_ARN` secret in GitHub repository settings
  - On pull requests to `main` and on pushes to `main`, workflows will automatically:
    - Run Pester unit tests for PowerShell scripts (JUnit XML results uploaded as `pester-results` artifact; results also published as a GitHub Check)
    - Validate and build AMIs with Packer (latest `packer-plugin-amazon` matching `~> 1` on each run)
    - Launch test instances and verify SSH connectivity
    - Test IMDSv2 enforcement (block IMDSv1, verify IMDSv2 works)
    - Lint PowerShell scripts with PSScriptAnalyzer (findings annotated inline on the PR)
    - Lint Markdown files with markdownlint
    - Clean up all test resources
  - **Concurrency**: The pull request workflows cancel superseded runs on rapid PR pushes (`cancel-in-progress: true`; `zizmor.yml` only for pull requests), while `cleanup-orphans.yml` and `refresh-base-ami.yml` never cancel. The AMI build's `concurrency` group is set in the two caller workflows; the reusable `build-and-test-ami.yml` has none of its own. The AMI build workflows use a tag-based orphan sweep (`WorkflowRunId=${{ github.run_id }}`) stamped on every Packer and workflow-created resource (including Packer's spot fleet launch templates, which Packer doesn't delete when a run is cancelled), with a final `Cleanup - Orphan Sweep` step (`if: always()`) that terminates/deregisters/deletes by that tag so mid-build cancellation leaves no leaked AWS resources.

## Project Conventions

- **Script Placement**: All provisioning scripts are in `files/`, referenced directly in both Packer templates. Repository tooling scripts (not baked into the image) are in `scripts/`.
- **PSScriptAnalyzer**: Rules and severities live only in `PSScriptAnalyzerSettings.psd1`, and the PSScriptAnalyzer version only in `scripts/Invoke-PSScriptAnalyzer.ps1`; CI, the pre-commit hook, and VS Code all use them. Fix findings rather than excluding rules where practical; use `Write-Output`, not `Write-Host`, in provisioning scripts.
- **Minimal Image**: The image includes only what is needed for SSH access (no package manager). Custom provisioners go in both templates, before `PrepareImage.ps1`, which must remain the last provisioner because it runs Sysprep; see "Customizing the image" in `README.md`.
- **No Hardcoded Secrets**: Sensitive variables (e.g., AWS credentials, `.pkrvars.hcl` files) are excluded via [.gitignore](./.gitignore).
- **IMDSv2-only**: The key-fetch task must use IMDSv2 (retrieve a token via `PUT /latest/api/token` with short TTL, do not persist tokens) and set instance/AMI metadata options to require IMDSv2.
- **ACLs**: The download-key.ps1 script sets `administrators_authorized_keys` with inheritance disabled (`/inheritance:r`) and grants Full (`F`) access to `Administrators` and `SYSTEM` via `icacls.exe`. `SetupSsh.ps1` applies the same explicit ACL to `download-key.ps1` itself, since the `DownloadKey` task runs it as SYSTEM at every boot.
- **Sysprep**: Uses EC2Launch for Sysprep, not the legacy Sysprep tool.
- **Documentation**: All Markdown file additions and changes must pass markdownlint validation before merging. The CI/CD pipeline enforces this on pull requests.
- **Pre-commit hooks** (`.pre-commit-config.yaml`): Run locally before each commit to catch issues early. Hooks cover: `markdownlint-cli2-docker` (Markdown), `packer_fmt` (HCL formatting), `zizmor` (the GitHub Actions workflow linter, for security and syntax; actionlint isn't used because it rejects the `$/` self-repository `uses:` syntax that zizmor's `self-repository` audit requires, which also means workflow `run:` scripts no longer get actionlint's shellcheck pass; the existing `# shellcheck disable=` comments are kept for anyone who runs it by hand), `gitleaks` (secret detection), `psscriptanalyzer` (a local `docker_image` hook that runs `scripts/Invoke-PSScriptAnalyzer.ps1` in `mcr.microsoft.com/powershell:7.5-ubuntu-24.04`, so no local `pwsh` is needed; the image has no multi-arch manifest, so it is pinned to `linux/amd64` and runs emulated on arm64 hosts), and standard hygiene (`trailing-whitespace`, `end-of-file-fixer`, `check-yaml`, `check-merge-conflict`, `check-added-large-files`, `mixed-line-ending`).

## Integration Points

- **AWS**: Uses the official Amazon Packer plugin and EC2 metadata for SSH key retrieval.
- **Windows Fast Launch**: Enabled for AMI performance.

## Maintenance & Documentation

**AGENTS.md is critical documentation for agents and future maintainers.** It must be kept up-to-date whenever:

- **Workflow behavior changes**: Updates to GitHub Actions workflows, job conditions, or CI/CD logic
- **Security policy modifications**: Changes to OIDC trust policies, credential handling, or permission scopes
- **Architecture changes**: Modifications to Packer configuration, provisioning scripts, or resource structure
- **New tools or integrations**: Adding new dependencies, AWS services, or external tools
- **CI/CD setup requirements**: Updates to setup guides or configuration procedures

When making changes to the project, always review AGENTS.md and update it alongside your code changes. This ensures consistency and helps agents understand the system correctly.

## References

- Packer templates: `aws-windows-ssh-2022.pkr.hcl` (2022) and `aws-windows-ssh-2025.pkr.hcl` (2025)
- Provisioning scripts: `files/`
- CI/CD workflows: `.github/workflows/`
- AWS OIDC setup guide: `.github/workflows/AWS_OIDC_SETUP.md`
- IAM policies for the CI role, the base AMI refresh role, and the optional SSM debugging build-instance role: `iam/`
- AMI manifest output: `packer-manifest.json` (generated during builds)
- Usage and rationale: `README.md`
