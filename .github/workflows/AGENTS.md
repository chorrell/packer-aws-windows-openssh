# AGENTS instructions for the workflows

These rules apply to the workflows in this directory and to the policies in `iam/`. The comments in each workflow
explain its steps. [`AWS_OIDC_SETUP.md`](./AWS_OIDC_SETUP.md) explains the roles and the policies.

## Rules for all workflows

- Refer to a workflow in this repository with the `$/` syntax, for example
  `$/.github/workflows/build-and-test-ami.yml`. The `self-repository` audit of zizmor requires it.
- Do not add actionlint, because it rejects the `$/` syntax. As a result, no hook runs ShellCheck on the `run:` scripts.
  Keep the `# shellcheck disable=` comments for persons who run it manually.
- Give secrets to a reusable workflow by name. Do not use `secrets: inherit`.

## AWS resources and tags

- Tag each AWS resource with `WorkflowRunId` when you create it, through `--tag-specifications`. The IAM policy rejects
  a later `create-tags` call.
- Do not put a `WorkflowRunId` tag on an encrypted base AMI. The orphan cleanup deletes resources that have this tag.
- Do not give `ec2:CopyImage` to the CI role. IAM cannot reliably limit it to source images that Amazon owns. Only the
  base AMI refresh role has it, and that role trusts only `main`.
- Do not let the CI role set the `Purpose`, `SourceAmiId` or `SourceAmiName` tags. The build trusts the `Purpose` tag to
  identify an encrypted base AMI. The CI role can create an image with any name.
- If you change `TEST_INSTANCE_TYPE`, also change the `LaunchTaggedInstances` statement in
  `iam/github-actions-policy.json`.
- Keep `iam/github-actions-policy.json` in agreement with the actions that the workflows use. In CloudTrail,
  `Username=GitHubActions` shows them.
- The trust policy accepts only the `main` and `pull_request` subjects. Do not add a wildcard.

## AMI build (`build-and-test-ami*.yml`)

- Keep one caller workflow for each Windows version. Do not use a matrix. The legs of a matrix share one `run_id`, and
  the Orphan Sweep of the first leg would delete the resources of the other leg.
- The callers set the `concurrency` group. Do not add one to the reusable workflow.
- Do not use `hashicorp/setup-packer`, because its release lookups intermittently fail with 504 errors.
- Do not cache the Packer plugins. `packer init` does not upgrade an installed plugin, and a cache would hold
  `packer-plugin-amazon` at an old version.
- Set `PACKER_GITHUB_API_TOKEN` only on the `packer init` step.
- Launch the test instance without `--metadata-options`. The IMDSv2 test must use the `imds_support` default of the AMI.
- Keep the cleanup steps and the Orphan Sweep as `if: always()`. Packer does not delete its launch templates when a run
  is cancelled.
- Dependabot PRs skip the build, because they cannot use the AWS credentials. This is intentional.

## Scheduled workflows

- GitHub disables a scheduled workflow after 60 days without activity in the repository. The `keepalive` job in
  `cleanup-orphans.yml` enables them again. Add each new scheduled workflow to its list.
- To keep a scheduled workflow disabled, also remove it from that list. If you do not, the next run enables it again.
- `cleanup-orphans.yml` must never delete a resource that has an empty `WorkflowRunId` tag. Local builds make these.
- `cleanup-orphans.yml` and `refresh-base-ami.yml` must not cancel a run that is in progress.
- `refresh-base-ami.yml` must filter by the image name when it deletes old copies. The tags do not record the Windows
  version.
- If a scheduled run fails, the `alert` job opens an issue. The next successful scheduled run closes it.
