
![Architecture Diagram](https://i.imgur.com/SiiP061.png)
# Overall Architecture
#### Pre-Processed Bucket: `pre-processed`
#### Post-Processed Bucket: `post-processed`
## Survey Data Flow
#### Custom Form
Upload individual submissions as JSON into Firehose
#### SurveyMonkey
The `survey-monkey-lambda` is triggered to get all responses since a predefined timeframe, in this case 7 days. Results are transformed into the same data shape as the custom survey (parquet-compliant) and uploaded into the Firehose stream

#### Then
1. The survey data in the Firehose stream is converted into Parquet format with the pre-defined Parquet schema in AWS Glue. Results are then dropped into a S3 `pre-processed` bucket
2. The `pivot-lambda` is triggered to consolidate all the Parquet since the last success and pivots it. Results are then uploaded into a S3 bucket `post-processed`
3. Glue crawlers run at scheduled time to process new data and update the Glue Data Catalog.
4. A Tableau connection can be made to Athena, where it can run queries against the data. 

## Phone Number Data Flow
#### Pre-Processed Bucket: `phone-numbers-database`
#### Post-Processed Bucket: `phone-numbers-for-notification`
1. Custom Survey submits a set of JSON phone number data into Firehose
2. Firehose converts the JSON into Parquet using a [pre-defined schema](https://github.com/healthworkerdata/handbook/wiki/Phone-Number-Schema)
3. The data is stored in the [S3 phone-numbers-database bucket](https://s3.console.aws.amazon.com/s3/buckets/phone-numbers-database/?region=us-east-1&tab=overview)
4. [AWS Glue Crawler](https://console.aws.amazon.com/glue/home?region=us-east-1#catalog:tab=crawlers) is run every week to grab new data and populate the AWS Glue Data Catalog
5. The phone number lambda is then triggered every week to run an AWS Athena query which will automatically output a CSV file into the [S3 phone-numbers-for-notification bucket](https://s3.console.aws.amazon.com/s3/buckets/phone-numbers-for-notification/?region=us-east-1&tab=overview)
6. Farooq is notified to grab the CSV file and use it to send the next set of text notifications


# Scheduled Data Refresh Rates
| on These Days 	| at Scheduled Time                                          	| it Triggers This Lambda                          	| Edit                                                                                               	|
|---------------	|------------------------------------------------------------	|--------------------------------------------------	|----------------------------------------------------------------------------------------------------	|
| Friday        	| 00:00:00 GMT<br>17:00:00 Pacific TIme<br>5 PM Pacific Time 	| Survey Monkey Lambda                             	| [Cloudwatch Rules](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#rules:)         	|
| Friday        	| 01:00:00 GMT<br>18:00:00 Pacific TIme<br>6 PM Pacific Time 	| Pivot Lambda                                     	| [Cloudwatch Rules](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#rules:)         	|
| Friday        	| 02:00:00 GMT<br>19:00:00 Pacific TIme<br>7 PM Pacific Time 	| AWS Glue Crawler (post-processed Bucket)         	| [AWS Glue Crawler](https://console.aws.amazon.com/glue/home?region=us-east-1#catalog:tab=crawlers) 	|
|               	|                                                            	|                                                  	|                                                                                                    	|
| Friday        	| 00:00:00 GMT<br>17:00:00 Pacific TIme<br>5 PM Pacific Time 	| AWS Glue Crawler (phone-numbers-database Bucket) 	| [AWS Glue Crawler](https://console.aws.amazon.com/glue/home?region=us-east-1#catalog:tab=crawlers) 	|
| Friday        	| 01:00:00 GMT<br>18:00:00 Pacific TIme<br>6 PM Pacific Time 	| Phone Number Lambda                              	| [Cloudwatch Rules](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#rules:)         	|

## [Slack Notifications](https://github.com/healthworkerdata/handbook/wiki/Slack-Notifications)
Matt!