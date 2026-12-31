# lambda.lodge104.net

Lodge 104 Lambda functions.

| Folder | Function | Deployed with | Formerly |
| --- | --- | --- | --- |
| [`lodgemaster-keys/`](lodgemaster-keys/) | Scrapes LodgeMaster session cookies | SAM + CodePipeline | `keys.lodgemaster.lambda.lodge104.net` |
| [`lodgemaster-members/`](lodgemaster-members/) | Syncs the member roster to DynamoDB | SAM + CodePipeline | `members.lodgemaster.lambda.lodge104.net` |
| [`lodgemaster-events/`](lodgemaster-events/) | Syncs events and attendees to DynamoDB | Terraform | `events.lodgemaster.lambda.lodge104.net` |
| [`mailerlite-sync/`](mailerlite-sync/) | Syncs members to MailerLite | SAM + CodePipeline | `sync.mailerlite.lambda.lodge104.net` |

Run the commands in each project's README from inside its folder. Release tags
from the old repositories are prefixed with the folder name, for example
`lodgemaster-keys/v1.1.1`.

## Deployments

Merging to `main` deploys a SAM project only when files in its folder change.
Each project has its own pipeline stack, named in its `samconfig.toml` under
`[pipeline.deploy.parameters]`.

`lodgemaster-events` has no pipeline. Run Terraform from
`lodgemaster-events/terraform/`; its state is stored at
`lambda.lodge104.net/lodgemaster-events/terraform.tfstate` in the
`lodge104-terraform-state` bucket.
