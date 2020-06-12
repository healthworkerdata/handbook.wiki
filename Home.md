
![Architecture Diagram](https://i.imgur.com/SiiP061.png)
# Overall Architecture
## Survey Data Flow
#### Custom Form
Upload individual submissions as JSON into Firehose
#### SurveyMonkey
The `survey-monkey-lambda` is triggered to get all responses since a predefined timeframe, in this case 7 days. Results are transformed into the same data shape as the custom survey (parquet-compliant) and uploaded into the Firehose stream. At the same time, the phone numbers associated with the response and timestamp is uploaded into the Phone Number Firehose stream to be used for the phone number notification list. 

#### Then
1. The survey data in the Firehose stream is converted into Parquet format with the pre-defined Parquet schema in AWS Glue. Results are then dropped into a S3 `prd-pre-processed` bucket
2. The `pivot` lambda is triggered to consolidate all the Parquet since the last success and pivots it. Results are then uploaded into a S3 bucket `prd-post-processed`
3. From here, Athena has a table connected to the `prd-post-processed` bucket that automatically collects any new data. 
4. A Tableau connection can be made to Athena, where it can run queries against the data. 

_The diagram shows the use of AWS Glue crawlers -- we don't need that anymore. It was used the first time to help generate the parquet schema from existing files in the s3 bucket, but we can also just manually create it. It isn't needed to update Athena's data catalog._

## Phone Number Data Flow
1. Custom Survey submits a set of JSON phone number data into Firehose
2. Firehose converts the JSON into Parquet using a [pre-defined schema](https://github.com/healthworkerdata/handbook/wiki/Phone-Number-Schema)
3. The data is stored in the S3 phone-numbers-database bucket
4. The phone number lambda is then triggered every week to run an AWS Athena query which will automatically output a CSV file into the S3 phone-numbers-for-notification bucket
5. Farooq is notified to grab the CSV file and use it to send the next set of text notifications

## Scheduled Data Refresh Rates
| on These Days 	| this Cloudwatch Rule                                                                          	| at this Time                                     	| Triggers This Lambda 	|
|---------------	|-----------------------------------------------------------------------------------------------	|--------------------------------------------------	|----------------------	|
| Friday        	| [phone-number-cron](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#rules:)   	| 00:00:00 GMT<br>17:00:00 Pacific TIme<br>5 PM PT 	| Survey Monkey Lambda 	|
| Friday        	| [pivot-lambda-cron](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#rules:)   	| 01:00:00 GMT<br>18:00:00 Pacific TIme<br>6 PM PT 	| Pivot Lambda         	|
| Friday        	| [phone-number-cron]((https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#rules:)) 	| 01:00:00 GMT<br>18:00:00 Pacific TIme<br>6 PM PT 	| Phone Number Lambda  	|

## AWS Resources 
| Resource      	| Development                    	| Production                         	| Description                                                                                                                                                                                                                                                                                               	|
|---------------	|--------------------------------	|------------------------------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| S3            	| pre-processed                  	| prd-pre-processed                  	| Pre-processed form data (data for SurveyMonkey and Custom Survey is dropped here)                                                                                                                                                                                                                         	|
| S3            	| post-processed                 	| prd-post-processed                 	| Post-processed form data where pivot lambda drops files for Athena                                                                                                                                                                                                                                        	|
| S3            	| phone-numbers-database         	| prd-phone-numbers-database         	| Pre-processed phone number & text notification data from SurveyMonkey and CustomSurvey                                                                                                                                                                                                                    	|
| S3            	| phone-numbers-for-notification 	| prd-phone-numbers-for-notification 	| Files created from the phone-number-lambda. CSV lists of phone numbers who submitted forms in the last 7 days (this can be changed in the lambda env vars) who wanted to be reminded. Note that SurveyMonkey defaults to opting-in.                                                                       	|
| S3            	| -                              	| hwda-form-app                      	| Production website files are stored here                                                                                                                                                                                                                                                                  	|
| S3            	| pivot-lambda                   	| prd-pivot-lambda                   	| Lambda layers for the pivot lambda are stored here. Aka, the panda & pyarrow lambda layer                                                                                                                                                                                                                 	|
| S3            	| survey-query-results           	| prd-survey-query-results           	| Anytime Athena runs a query, resulting data from the query is stored as CSV files in this bucket                                                                                                                                                                                                          	|
| Glue Database 	| survey-results                 	| survey-results                     	| This database stores the survey and phone number data                                                                                                                                                                                                                                                     	|
| Glue Table    	| phone_numbers_database         	| prd_phone_numbers_database         	| This table is used as the parquet schema incoming JSON data from Firehose is converted to. It is what phone-number-lambda triggers an Athena query against to create the phone number list                                                                                                                	|
| Glue Table    	| post_processed                 	| prd_post_processed                 	| This table is a paquet schema, created from the post-processed S3 bucket and is for the Athena to Tableau connection that the data analysts will utilize.                                                                                                                                                 	|
| Glue Table    	| pre_processed                  	| pre_processed                      	| This table is used purely as the parquet schema for incoming JSON data from Firehose                                                                                                                                                                                                                      	|
| Lambda        	| notificationLambda             	| notificationLambda                 	| This is the lambda thats used to pass lambda results to the HWDA slack channels                                                                                                                                                                                                                           	|
| Lambda        	| testPivot                      	| pivot                              	| This lambda consolidates and pivots the survey data, then drops it into the post-processed folder                                                                                                                                                                                                         	|
| Lambda        	| surveyMonkeyLambda             	| surveyMonkeyLambda                 	| This lambda will fetch all SurveyMonkey responses since a pre-defined amount of time (7 days), convert it to the correct data shape that matches the custom surveys, then drop it into the survey Firehose. Phone number data is also extracted, transformed, then dropped into the Phone Number Firehose 	|
| Lambda        	| phoneNumberLambda              	| phoneNumberLambda                  	| This lambda triggers an Athena query against the phone numbers database table/data                                                                                                                                                                                                                        	|
| IAM User      	| lambda-deployer                	| lambda-deployer                    	| This user and corresponding aws keys can be used to deploy any lambda functions in our Continuous Deployment pipeline                                                                                                                                                                                     	|
| Slack Channel 	| dev-aws-notifications          	| prd-aws-notifications              	| The success & error results of all lambdas will be sent to these slack channels                                                                                                                                                                                                                           	|

## Deploying new code to these environments (CI CD)
All repos (lambdas + survey-app) have Continuous Integration & Continuous Deployment. 
- Pushes to branches that start with `bug/` or `feature/`, and Pull Request's open to `development` will trigger CI that runs the test suite
- Pushes to `development` will trigger an automatic deployment to the `development` versions of that code. For example, pushes in the `pivot-lambda` `development` branch will update the lambda in the Development version of AWS. `development` changes in `survey-app` will deploy a new heroku site. 
- Pushes to `master` will trigger an automatic deployment to the `master` versions of that code