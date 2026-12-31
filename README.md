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

## Moving the pipelines to this repository

Existing pipeline stacks keep their stored `FullRepositoryId`, so they follow
the old repositories until each one is updated once. First make sure the
CodeStar (GitHub) connection can access this repository and these changes are on
`main`. Then, for each of `lodgemaster-keys`, `lodgemaster-members` and
`mailerlite-sync`:

```bash
cd <folder>
sam deploy -t codepipeline.yaml --stack-name <pipeline-stack-name> \
  --capabilities CAPABILITY_NAMED_IAM --region us-east-1 \
  --parameter-overrides FullRepositoryId=Lodge104/lambda.lodge104.net
```

The pipeline stack name is in the folder's `samconfig.toml`, under
`[pipeline.deploy.parameters]`. Confirm that any other parameters you have
customised keep their values in the change set. Afterwards, archive the old
repository.

`lodgemaster-events` has no pipeline; its Terraform state key is unchanged.
