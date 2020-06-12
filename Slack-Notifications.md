
### What it does



### How to adjust it

The lambda is currently configured to post notifications in the `#prd-aws-notifications` channel of the Health Worker Data Slack workplace. In it's current version, it can only post to one channel at a time. To move it to a different channel, edit the configuration in the [Incoming Webhooks integration of the HWDA Slack workplace](https://healthworkerdata.slack.com/services/B014V429BPC "Incoming Webhooks: Slack")

Select a different channel in the Post to Channel dropdown, or click 'create a new channel'

Copy the URL that is shown in the next box - Webhook URL

In the [AWS Lambda console](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/notificationLambda?tab=configuration) under the Configuration tab, edit the value for the environment variable `SLACK_URL` to match the URL you just copied


### How to add add notifications to a new lambda