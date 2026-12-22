# AGENTS instructions for `packer-aws-windows-openssh`

This repository builds AWS AMIs for Windows Server 2022 and 2025 with Packer. The AMIs include OpenSSH.

This file gives only the rules and the causes that the code does not show. For other details, read the comments in the
code and these documents:

- [`README.md`](./README.md): how to build, encryption, how to debug a failed build, how to customize the image
- [`.github/workflows/AGENTS.md`](./.github/workflows/AGENTS.md): the rules for the workflows. Read it before you
  change a workflow or a policy in `iam/`.
- [`.github/workflows/AWS_OIDC_SETUP.md`](./.github/workflows/AWS_OIDC_SETUP.md): the AWS roles and the cause of each
  limit in the IAM policies

## Packer templates

- Change `aws-windows-ssh-2022.pkr.hcl` and `aws-windows-ssh-2025.pkr.hcl` together. Only the comments and the defaults
  of `ami_name_prefix`, `image_name` and `source_ami_name` can be different. `tests/Templates.Tests.ps1` enforces this.
- Always give the template file name to Packer. Do not use `.`, because the definitions in the two templates collide.
- Use only Nitro instance types. The 2025 AMIs boot in UEFI mode and do not support other types.
- If you change `spot_instance_types`, also change the `LaunchTaggedInstances` statement in
  `iam/github-actions-policy.json`. If you do not, launches in CI fail.
- `PrepareImage.ps1` must be the last provisioner, because it runs Sysprep. Put custom provisioners before it, in the
  two templates.
- `PrepareImage.ps1` accepts exit code `2300218`. Sysprep stops the instance and the SSH connection drops before the
  script can return an exit code. Packer reports this as `2300218`.
- Packer also applies `run_tags` to its temporary security group and key pair. The orphan cleanup finds them by the
  `WorkflowRunId` tag.
- Do not set `iam_instance_profile` in CI. The CI role has no `iam:PassRole`, and this is intentional.

## Provisioning scripts

- Put provisioning scripts in `files/`. The two templates share them. Put repository tools in `scripts/`.
- Keep the image minimal. It includes only the items that SSH access needs, and no package manager.
- `SetupSsh.ps1` runs as EC2Launch v2 user data. Packer never shows its output. The script records a transcript in
  `C:\ProgramData\Amazon\EC2Launch\log\SetupSsh-transcript.log`. Pipe the output of native commands to `Write-Output`,
  or the transcript does not include it.
- The key download must use IMDSv2 with a token that has a short life. Do not save the token.
- Only `SYSTEM` and `Administrators` can have access to `administrators_authorized_keys` and `download-key.ps1`.
  The `DownloadKey` task runs `download-key.ps1` as SYSTEM at each boot. Set the ACL explicitly.
- Run Sysprep through EC2Launch. Do not use the legacy Sysprep tool.
- Use `Write-Output`, not `Write-Host`.
- Do not commit credentials or `.pkrvars.hcl` files.

## Tests and lint

Run the Pester tests from the root of the repository:

```sh
pwsh -Command "Invoke-Pester -Path './tests' -Output Detailed"
```

- Before a commit, run the pre-commit hooks. The `psscriptanalyzer` hook uses Docker, thus it does not need a local
  `pwsh`.
- The PSScriptAnalyzer rules are only in `PSScriptAnalyzerSettings.psd1`. Its version is only in
  `scripts/Invoke-PSScriptAnalyzer.ps1`. Correct a finding. Do not exclude the rule, unless there is no practical
  alternative.
- A change to `files/**` or to the reusable workflow builds the two AMIs in CI. Each build uses AWS resources for 20 to
  30 minutes.

## How to maintain this file

When you change a workflow, a policy, a template or a script, make sure that this file and
`.github/workflows/AGENTS.md` are still correct.

Add only the information that a reader cannot get from the code, for example a constraint, a failure mode or the cause
of a decision. Put an explanation of one line of code in a comment next to that line. Do not write a summary of what a
workflow or a script does.
