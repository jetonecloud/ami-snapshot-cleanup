# ami-snapshot-cleanup

One Python script that finds AMIs and EBS snapshots that look unused, shows
what they cost, and deletes them only when you ask and confirm.

Dry run by default. No server, no scheduler, no config file. It runs on your
machine with your AWS credentials.

## Quick start

```sh
pip install boto3
python3 cleanup.py --region us-east-1            # dry run: prints a plan
python3 cleanup.py --region us-east-1 --delete   # shows the plan, then asks
```

`--delete` makes you type your AWS account ID to confirm. There is no flag to
skip that. Every deletion is logged to `ami-snapshot-cleanup.log`.

Before your first real delete, set up a
[Recycle Bin](https://docs.aws.amazon.com/ebs/latest/userguide/recycle-bin.html)
rule for AMIs and snapshots so a mistake can be undone. The script warns you if
there isn't one.

## Flags

| Flag | Default | Meaning |
|---|---|---|
| `--region` | (required) | Region to scan. Repeatable. |
| `--profile` | default profile | AWS profile to use. |
| `--older-than` | 90 | Only consider resources older than this many days. |
| `--name-prefix` | none | Only consider AMIs whose name starts with this. |
| `--keep-latest` | 3 | Always keep this many newest AMIs per name group. |
| `--exclude-tag` | `Keep=true` | `KEY=VALUE` tag that protects a resource. Repeatable. |
| `--include-orphan-snapshots` | off | Also consider snapshots that back no registered AMI. |
| `--delete` | off | Delete, after showing the plan and confirming. |
| `--output` | none | Write the plan to a `.csv` or `.json` file. |

## What counts as unused

An AMI is deleted only if it is older than `--older-than`, not among the
`--keep-latest` newest in its name group, not used by any instance, launch
template, launch configuration or Auto Scaling group, not shared or public,
not deregistration-protected, and not matching an `--exclude-tag`.

A snapshot is deleted only with the AMI it backs, or as an orphan if you pass
`--include-orphan-snapshots`. Snapshots that are locked, owned by another
account, or managed by AWS Backup or Data Lifecycle Manager are always skipped.

If a check can't be completed (usually a missing permission), the resource is
skipped. Unknown is never treated as safe to delete.

## Limitations

- It only sees what AWS exposes. An AMI ID hardcoded in Terraform, CI or an
  SSM parameter is invisible, so review the plan before deleting.
- Cost figures are an upper bound. Snapshots are incremental, so real savings
  are usually lower.
- One account per run. It does not schedule anything.

## Permissions

[`iam/policy.json`](iam/policy.json) has a read-only statement for dry runs and
a write statement with two actions for `--delete`: `ec2:DeregisterImage` and
`ec2:DeleteSnapshot`.

## More

[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) ·
Apache-2.0, see [LICENSE](LICENSE).

Built by [Jet1](https://jetonecloud.com), a managed DevOps team.
