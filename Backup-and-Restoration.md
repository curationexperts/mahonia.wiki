The overall process of backing up and restoring from backup are handled by AWS services. 

## Creating a nightly backup
To create a nightly snapshot of the primary disk for the production system, follow this guide: [Schedule Automated Amazon EBS Snapshots Using CloudWatch Events](https://docs.aws.amazon.com/AmazonCloudWatch/latest/events/TakeScheduledSnapshot.html) 

## Seeing your backups
The nightly snapshots created by this process will be visible in the Elastic Block Store --> Snapshots area of the AWS console.

## Restoring from backup
Should you need to restore from backup follow this guide: [Restoring an Amazon EBS Volume from a Snapshot](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-restoring-volume.html)