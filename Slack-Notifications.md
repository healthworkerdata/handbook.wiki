
### What it does

Automated Slack notifications provide regular, at-a-glance updates on the various steps in the data pipeline. As each AWS lambda executes, a response is sent to a dedicated Slack channel with the outcome and any relevant information (such as a link to the CloudWatch logs, or the location of a newly uploaded CSV file). The team can be notified of any errors along the way, which might require manually triggering a lambda, and can confirm that scheduled events are happening as expected.


### How to adjust it

The lambda is currently configured to post notifications in the `#prd-aws-notifications` channel of the Health Worker Data Slack workplace. In its current version, it can post notifications to one channel at a time. To move it to a different channel, edit the configuration in the [Incoming Webhooks integration of the HWDA Slack workplace](https://healthworkerdata.slack.com/services/B014V429BPC "Incoming Webhooks: Slack")

Select a different channel in the Post to Channel dropdown, or click 'create a new channel'

Copy the URL that is shown in the next box - Webhook URL

In the [AWS Lambda console](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/notificationLambda?tab=configuration) under the Configuration tab, edit the value for the environment variable `SLACK_URL` to match the URL you just copied


### How to add add notifications to a new lambda

Adding notifications to a new 