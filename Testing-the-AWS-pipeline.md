# Testing the AWS pipeline

## Steps

```
SM lambda -> Firehose -> S3
Custom survey -> Firehose -> S3

S3 -> Pivot lambda -> S3

S3 -> Glue crawler -> Phone Number lambda -> Athena -> S3
```

---

### SurveyMonkey Lambda

Input: CRON trigger

```json
{
  "id": "cdc73f9d-aea9-11e3-9d5a-835b769c0d9c",
  "detail-type": "Scheduled Event",
  "source": "aws.events",
  "account": "123456789012",
  "time": "2020-06-04T00:00:00Z",
  "region": "us-east-1",
  "resources": ["arn:aws:events:us-east-1:123456789012:rule/ExampleRule"],
  "detail": {}
}
```

Environment Variables (default):

```
NUM_OF_DAYS_TO_EXTRACT = 7
```

Lambda makes a request to the SurveyMonkey API, fetching survey responses and survey details (for the 3 live versions of the survey) for the number of days specified (7 by default) up to the triggering event time.

If for some reason the lambda is triggered without a time specified (e.g. when it is triggered manually), it will use the current timestamp at execution.

Successful response example:

```json
{
  "status": "SUCCESS",
  "message": "DATA_SENT_THROUGH_FIREHOSE",
  "numOfProcessedResponses": 7
}
```

Output (Success):

- If survey data is found for the specified time period, it is sent through Firehose for conversion to Parquet file format. Final Parquet files are sent to S3 bucket `pre-processed` in folders corresponding to date and time of survey submission (e.g. `2020/05/21/17/[parquet_file]`)
- If no survey data is found, expect to see a note in the logs that data was fetched successfully, but that there was no data for the specified time period.
- In both cases, a `SUCCESS` notification will be sent to Slack
- CloudWatch Logs will show each fetch attempt to SurveyMonkey API and the results. If data is successfully fetched and sent through Firehose, the number of processed responses will be logged as well

Output (Error):

- If there are errors when fetching data from SurveyMonkey, an `ERROR` notification will be sent to Slack
- If there's an error when converting a file to Parquet format in the Firehose step, a corrupted file will be sent to the `pre-processed` S3 bucket, under a folder called either `ERROR_format-conversion-failed` or `format-conversion-failed`

#### Potential Issues

- If there's an error in the Parquet conversion (i.e. because of incomplete/incorrect survey data), a corrupted file is still placed in S3 bucket. However, the Pivot lambda accounts for these errors and should ignore corrupted files
- All of the lambdas need to be using UTC (0 offset) timestamps to ensure no files are missed at any step

#### To Test

In the AWS Lambda console, create a test event that has the shape of a CRON trigger (above) and click 'Test'

---

### Pivot Lambda

input: CRON trigger

```json
{
  "id": "cdc73f9d-aea9-11e3-9d5a-835b769c0d9c",
  "detail-type": "Scheduled Event",
  "source": "aws.events",
  "account": "123456789012",
  "time": "2020-06-04T00:00:00Z",
  "region": "us-east-1",
  "resources": ["arn:aws:events:us-east-1:123456789012:rule/ExampleRule"],
  "detail": {}
}
```

Environment Variables(default):

```
S3_POST_PROCESSED_BUCKET_NAME = post-processed
S3_PRE_PROCESSED_BUCKET_NAME = pre-processed
```

Lambda takes survey response data from both SurveyMonkey and Custom Survey, consolidates into one Parquet file, and performs a pivot transformation to a shape that can be used in data analysis. It looks into the S3 bucket `post-processed` to find the most recent successful upload, based on the `lastModified` property. It then collects any new file from the S3 bucket `pre-processed` that was created after the last successful upload and consolidates them into one Parquet file to be transformed.

If the lambda is triggered without an event time, the current timestamp at execution will be used.

Lambda Response:

```node
null //Note: this lambda does not return a response object
```

Output (Success):

- Final consolidated Parquet file is uploaded to S3 bucket `post-processed` with a filename corresponding to the time of last success and the current time
- If no new files were found between the time of last success and the triggering event time, nothing is uploaded to S3 and the lambda execution ends
- In both cases, a `SUCCESS` notification is sent to Slack, and notes are logged in the CloudWatch Log stream

Output (Error):

- If any errors are encountered in downloading files from S3, reading Parquet files and pivoting, or uploading final file to `post-processed` bucket, an `ERROR` notification will be send to Slack, and notes logged in CloudWatch Logs

#### To Test

In the AWS Lambda console, create a test event that has the shape of a CRON trigger (above) and click 'Test'

---

### Phone Number Lambda

input: CRON trigger

```json
{
  "id": "cdc73f9d-aea9-11e3-9d5a-835b769c0d9c",
  "detail-type": "Scheduled Event",
  "source": "aws.events",
  "account": "123456789012",
  "time": "2020-06-04T00:00:00Z",
  "region": "us-east-1",
  "resources": ["arn:aws:events:us-east-1:123456789012:rule/ExampleRule"],
  "detail": {}
}
```

Environment Variables (default):

```
ATHENA_OUTPUT_LOCATION = s3://phone-numbers-for-notification/
NUM_OF_DAYS_TO_EXTRACT = 7
```

Lambda constructs and runs an AWS Athena query

Successful Response Example:

```json
{
  "status": "SUCCESS",
  "message": "COMPLETED_ATHENA_QUERY",
  "outputLocation": "s3://phone-numbers-for-notification/300ee124-622e-41cb-ab77-5f6e9fb3c3be.csv",
  "response": {
    "QueryExecution": {
      "QueryExecutionId": "300ee124-622e-41cb-ab77-5f6e9fb3c3be",
      "Query": "SELECT DISTINCT phone_number FROM \"survey_results\".\"phone_numbers_database\" WHERE partition_0 = '2020' AND partition_1 = '05' AND partition_2 IN ('25', '26', '27', '28', '29', '30', '31')",
      "StatementType": "DML",
      "ResultConfiguration": {
        "OutputLocation": "s3://phone-numbers-for-notification/300ee124-622e-41cb-ab77-5f6e9fb3c3be.csv"
      },
      "QueryExecutionContext": {},
      "Status": {
        "State": "SUCCEEDED",
        "SubmissionDateTime": "2020-06-09T23:30:30.018Z",
        "CompletionDateTime": "2020-06-09T23:30:30.965Z"
      },
      "Statistics": {
        "EngineExecutionTimeInMillis": 773,
        "DataScannedInBytes": 0,
        "TotalExecutionTimeInMillis": 947,
        "QueryQueueTimeInMillis": 121,
        "QueryPlanningTimeInMillis": 613,
        "ServiceProcessingTimeInMillis": 53
      },
      "WorkGroup": "primary"
    }
  }
}
```

Output (Success):

- A final CSV file for the specified time period will be uploaded to the S3 bucket `phone-numbers-for-notification`
- A `SUCCESS` notification will be sent to Slack, including a link to the CSV file

Output (Error):

- No CSV file will be uploaded to S3
- An `ERROR` notification will be sent to Slack, as well as logged in the CloudWatch Logs

#### To Test

In the AWS Lambda console, create a test event that has the shape of a CRON trigger (above) and click 'Test'

---

### Notification Lambda

Input: Lambda Response (example):

```json
{
  "sender": "Survey Monkey Lambda",
  "body": {
    "status": "SUCCESS",
    "message": "DATA_SENT_THROUGH_FIREHOSE",
    "numOfProcessedResponses": 7
  },
  "logs": "2020/06/09/[$LATEST]758d3b658b914607b396aa212bf78161"
}
```

Environment Variables:

```
SLACK_URL = https://hooks.slack.com/services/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
```

Lambda is invoked by each of the other lambdas in the data pipeline when they finish executing. It constructs a message payload and sends a `POST` request to the Slack API to post a message in the connected channel.

Lambda Response:

```node
null //Note: this lambda does not return a response object
```

Output (Success):

- A message will be posted in the appropriate Slack channel with information on the outcome of the triggering lambda's execution.
- The status will either be `SUCCESS` or `ERROR` based on the outcome, and it will include relevant information and links to CloudWatch Logs

Output (Error):

- If an error is encountered when making the request to the Slack API, no notification will be received and the error will be logged in the triggering lambda's CloudWatch Logs

#### Potential Issues

- Each triggering lambda needs to have the appropriate permissions to invoke the notification lambda, permissions will need to be updated when moving from DEV -> PRD, or potentially for other future changes
- URL generation for links CloudWatch Logs might need to be updated when moving from DEV -> PRD

#### To Test

In the AWS Lambda console, create a test event that has the shape of a Lambda response object (above) and click 'Test'. Additionally, a notification should be sent each time any of the other lambdas are triggered for testing.
