
### What it does

Automated Slack notifications provide regular, at-a-glance updates on the various steps in the data pipeline. As each AWS lambda executes, a response is sent to a dedicated Slack channel with the outcome and any relevant information (such as a link to the CloudWatch logs, or the location of a newly uploaded CSV file). The team can be notified of any errors along the way, which might require manually triggering a lambda, and can confirm that scheduled events are happening as expected.

**After a successful execution,** the notification will contain a complete response object returned by the triggering lambda (marked with a green bar to indicate a success). It will also link directly to any new files created (if appropriate), as well as the logs for the specific execution. 

![An example of a successful response notification](https://user-images.githubusercontent.com/41033651/84582606-f41bef00-ada2-11ea-863b-156c301e1994.png)

**When an error occurs** in the data pipeline, the notification will contain a descriptive error message (if available) along with the full response – this time marked with a red bar - as well as the link to the CloudWatch logs.

![An example of an error notification](https://user-images.githubusercontent.com/41033651/84582633-74425480-ada3-11ea-81e1-37db25e050f4.png)

### How to adjust it

**Changing Destination Slack Channel**

The lambda is currently configured to post notifications in the `#prd-aws-notifications` channel of the Health Worker Data Slack workplace. In its current version, it can post notifications to one channel at a time. To move it to a different channel, edit the configuration in the [Incoming Webhooks integration of the HWDA Slack workplace](https://healthworkerdata.slack.com/services/B014V429BPC "Incoming Webhooks: Slack").

**1. Select a different channel in the Post to Channel dropdown, or click 'create a new channel'**

![Slack Webhooks Post to Channel settings](https://user-images.githubusercontent.com/41033651/84582168-74d7ec80-ad9d-11ea-9c99-8329a307c0e7.png)

**2. Copy the URL that is shown in the next box - Webhook URL**

![Slack Webhook URL](https://user-images.githubusercontent.com/41033651/84582186-bb2d4b80-ad9d-11ea-85b0-3c3072e52126.png)

**3. Update on AWS**

In the [AWS Lambda console](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/notificationLambda?tab=configuration) under the Configuration tab, edit the value for the environment variable `SLACK_URL` to match the URL you just copied.

![Updating environment variable in AWS Lambda console](https://user-images.githubusercontent.com/41033651/84582536-19f4c400-ada2-11ea-80e2-6a80c6aa61c7.png)


### How to add add notifications to a new lambda

Adding notifications to a new 