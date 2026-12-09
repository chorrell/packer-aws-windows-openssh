# Windows AMI with ssh

[![Build and Test AMI (2022)](https://github.com/chorrell/packer-aws-windows-openssh/actions/workflows/build-and-test-ami-2022.yml/badge.svg)](https://github.com/chorrell/packer-aws-windows-openssh/actions/workflows/build-and-test-ami-2022.yml)
[![Build and Test AMI (2025)](https://github.com/chorrell/packer-aws-windows-openssh/actions/workflows/build-and-test-ami-2025.yml/badge.svg)](https://github.com/chorrell/packer-aws-windows-openssh/actions/workflows/build-and-test-ami-2025.yml)
[![Test PowerShell Scripts](https://github.com/chorrell/packer-aws-windows-openssh/actions/workflows/test.yml/badge.svg)](https://github.com/chorrell/packer-aws-windows-openssh/actions/workflows/test.yml)
[![PSScriptAnalyzer](https://github.com/chorrell/packer-aws-windows-openssh/actions/workflows/PSScriptAnalyzer.yml/badge.svg)](https://github.com/chorrell/packer-aws-windows-openssh/actions/workflows/PSScriptAnalyzer.yml)

This repository contains Packer templates and supporting files for creating AWS Windows AMIs with OpenSSH. The code in this repository is inspired by this [blog post](https://operator-error.com/2018/04/16/windows-amis-with-even/) and accompanying [code](https://github.com/jen20/packer-aws-windows-ssh).

This is an updated implementation of `packer-aws-windows-ssh` with the following changes:

- The Packer templates are coded in [HCL2](https://developer.hashicorp.com/packer/guides/hcl) rather than JSON.
- There are two templates, which share the scripts in `files/`:
  - `aws-windows-ssh-2022.pkr.hcl` builds a Windows Server 2022 image (AMI names start with `windows-base-2022`)
  - `aws-windows-ssh-2025.pkr.hcl` builds a Windows Server 2025 image (AMI names start with `windows-base-2025`)
- OpenSSH is installed with `Add-WindowsCapability` per <https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=powershell#install-openssh-for-windows>. Windows Server 2025 ships OpenSSH installed but not enabled, so the same script only enables it there.
- The code for downloading the ssh key is somewhat simplified and saves it to `$env:ProgramData\ssh\administrators_authorized_keys`
- Sysprep is run via the newer [EC2launch](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/ec2launch.html)
- The template enables [Fast Launch](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/win-ami-config-fast-launch.html) for the AMI (see `enable_fast_launch = true`)
- The AMI and its snapshots are encrypted with the default `aws/ebs` KMS key (see [Encryption and build time](#encryption-and-build-time))
- Password authentication is disabled; SSH access is key-only

## Usage

In order to build this image you need an AWS account and an access key. Once you have that you need to set the following environment variables:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_DEFAULT_REGION`

You can put this in your `.zshrc` or `.bashrc` file, for example:

```bash
# AWS packer config
export AWS_ACCESS_KEY_ID="<ACCESS_KEY>"
export AWS_SECRET_ACCESS_KEY="<AWS_SECRET_ACCESS_KEY>"
export AWS_DEFAULT_REGION="ca-central-1"
```

Once that's setup you'll need to initialize the template:

```bash
packer init aws-windows-ssh-2022.pkr.hcl
```

Now build the image:

```bash
packer build aws-windows-ssh-2022.pkr.hcl
```

For Windows Server 2025, use `aws-windows-ssh-2025.pkr.hcl` instead. Always name the template file: Packer loads every `*.pkr.hcl` file in a directory, so `packer init .` and `packer build .` fail with duplicate definitions.

The Windows Server 2025 AMIs boot in UEFI mode and support [Nitro](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-nitro-instances.html) instance types only. The build's spot instance types and CI's test instance type all qualify.

## Encryption and build time

The build instance's root volume sets `encrypted = true` in `launch_block_device_mappings`, so the AMI and its snapshots are encrypted with the account's default `aws/ebs` KMS key. This doesn't depend on the account's [EBS encryption by default](https://docs.aws.amazon.com/ebs/latest/userguide/encryption-by-default.html) setting, and it avoids `encrypt_boot`, which creates an intermediate unencrypted AMI and copies it (requiring `ec2:CopyImage`).

Encryption can make AMI creation much slower. The Windows base AMI published by AWS is unencrypted, so an encrypted build volume launched from it shares no snapshot history with it. As a result, the AMI's snapshot is a full copy of every block in use (roughly 25–30 GB for Windows Server 2022) rather than an incremental snapshot of the changes the build made. Expect the "Waiting for AMI to become ready" step to take 30 minutes or more, compared with about 5 minutes for an unencrypted build.

### Building from an encrypted base AMI

To avoid the full copy, build from an **encrypted copy** of the AWS base AMI in your own account. The build volume then shares snapshot history with that copy, so the AMI's snapshot only contains the build's changes.

The template's `source_ami_owner`, `source_ami_name`, and `source_ami_purpose` variables choose the base AMI. By default they use Amazon's AMI. To use an encrypted copy:

```bash
packer build \
  -var "source_ami_owner=self" \
  -var "source_ami_name=encrypted-Windows_Server-2022-English-Full-Base-*" \
  -var "source_ami_purpose=encrypted-base-ami" \
  aws-windows-ssh-2022.pkr.hcl
```

`source_ami_purpose` adds a `Purpose` tag filter, so only a copy tagged `Purpose=encrypted-base-ami` matches, never an image that only has a matching name. In the CI account this matters: the CI role can create images with any name, but it can't set the `Purpose` tag.

For Windows Server 2025, use `encrypted-Windows_Server-2025-English-Full-Base-*` and `aws-windows-ssh-2025.pkr.hcl`.

CI does this. The [`refresh-base-ami.yml`](.github/workflows/refresh-base-ami.yml) workflow checks weekly for new AWS Windows Server 2022 and 2025 base AMIs, copies each one encrypted as `encrypted-<source name>` (tagged `Purpose=encrypted-base-ami`), and keeps the newest 2 copies of each version. The first copy of each new base AMI takes the full-copy time once. The CI build warns if the copy is behind Amazon's latest AMI. To create a copy by hand in another account or region:

```bash
aws ec2 copy-image --encrypted \
  --source-region us-east-1 --source-image-id <amazon-ami-id> \
  --name "encrypted-<amazon-ami-name>" \
  --tag-specifications "ResourceType=image,Tags=[{Key=Purpose,Value=encrypted-base-ami}]"
```

For builds from Amazon's unencrypted AMI, Packer's default wait for an AMI is 30 minutes (120 checks, 15 seconds apart), which isn't enough. The template raises it with an `aws_polling` block (120 checks, 30 seconds apart, up to 60 minutes). This only extends the timeout; it doesn't slow down builds that finish sooner.

Some notes:

- Shrinking `volume_size` doesn't speed this up. Snapshots only contain blocks that have been written, so the unused space on the 100 GB volume isn't copied.
- AMIs encrypted with the `aws/ebs` key can't be shared with other AWS accounts. To share the AMI, set `kms_key_id` on the root volume to a customer-managed KMS key and grant the other accounts access to that key.

## Debugging a failed build

`files/SetupSsh.ps1` runs as EC2Launch v2 user data, before SSH is available, so Packer never sees its output. If it fails, the build just times out waiting for SSH, and because SSH is what's broken you can't connect to read the logs. To debug, give the build instance an instance profile so you can open a shell with [SSM Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) instead. The Windows Server base AMI already includes the SSM Agent.

### One-time setup

Create a role and instance profile named `packer-build-ssm` with the AWS managed `AmazonSSMManagedInstanceCore` policy, using [`iam/build-instance-trust-policy.json`](iam/build-instance-trust-policy.json):

```bash
aws iam create-role --role-name packer-build-ssm \
  --assume-role-policy-document file://iam/build-instance-trust-policy.json
aws iam attach-role-policy --role-name packer-build-ssm \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name packer-build-ssm
aws iam add-role-to-instance-profile --instance-profile-name packer-build-ssm \
  --role-name packer-build-ssm
```

The IAM identity that runs Packer also needs [`iam/build-instance-pass-role-policy.json`](iam/build-instance-pass-role-policy.json) (replace `YOUR_ACCOUNT_ID`), which allows `iam:PassRole` for that role to EC2 and `iam:GetInstanceProfile`, which Packer uses to check the profile exists. To open sessions you need `ssm:StartSession` and the [Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) for the AWS CLI. The build instance needs outbound HTTPS to the SSM endpoints, which the default VPC's public subnets provide.

### Debugging

Build with the profile and `-on-error=ask`:

```bash
packer build -var "iam_instance_profile=packer-build-ssm" -on-error=ask aws-windows-ssh-2022.pkr.hcl
```

When the build fails, Packer pauses and leaves the instance running. Find the instance ID in Packer's output (`Instance ID: i-...`) and open a PowerShell session:

```bash
aws ssm start-session --target <instance-id>
```

Useful logs:

- `C:\ProgramData\Amazon\EC2Launch\log\SetupSsh-transcript.log`: a transcript of `SetupSsh.ps1`, including the error that stopped it
- `C:\ProgramData\Amazon\EC2Launch\log\agent.log`: EC2Launch v2's log, including the user data exit code and the paths to the script's `Output.tmp` and `Err.tmp`

When you're done, answer `c` (clean up) at Packer's prompt so it deletes the instance, security group, key pair, and launch template. Avoid `-on-error=abort`: it leaves those resources behind, and local builds have no `WorkflowRunId` tag, so [`cleanup-orphans.yml`](.github/workflows/cleanup-orphans.yml) won't remove them.

Only pass the profile when debugging. Opening a session creates a local administrator account, `ssm-user`, on the instance, so don't let a build you've opened a session on go on to produce an AMI you'll use. CI doesn't set `iam_instance_profile`, and its role deliberately has no `iam:PassRole`.

## Customizing the image

The image intentionally includes only what's needed for SSH access. To add your own software or configuration, add a provisioner to the `build` block in `aws-windows-ssh-2022.pkr.hcl` (and `aws-windows-ssh-2025.pkr.hcl`, to keep the templates in sync), before the `PrepareImage.ps1` provisioner. `PrepareImage.ps1` must run last because it removes build-time SSH keys and runs Sysprep.

For example, to install a pinned version of [Chocolatey](https://chocolatey.org) and a pinned package:

```hcl
provisioner "powershell" {
  # The Chocolatey install script installs the version in chocolateyVersion
  # instead of the latest release
  environment_vars = ["chocolateyVersion=2.7.4"]
  inline = [
    "Set-ExecutionPolicy Bypass -Scope Process -Force",
    "[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072",
    "Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))",
    "choco install git --version=2.55.0.5 -y",
  ]
}
```

Anything installed this way is baked into every instance launched from the AMI, so pin versions as shown above. Pinning `chocolateyVersion` controls which Chocolatey release is installed, but `install.ps1` itself is always fetched fresh. To guard against changes to it, download it, compare its SHA-256 hash to a known value, and only then run it.
