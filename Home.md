
![Architecture Diagram](https://i.imgur.com/SiiP061.png)
# Overall Architecture
### Survey Data Flow


### Phone Number Data Flow


### Scheduled Data Refresh Rates
| on These Days 	| at Scheduled Time                                    	| it Triggers This Lambda                  	| Edit                                                                                               	|
|---------------	|------------------------------------------------------	|------------------------------------------	|----------------------------------------------------------------------------------------------------	|
| Friday        	| 00:00:00 GMT 17:00:00 Pacific TIme 5 PM Pacific Time 	| Survey Monkey Lambda                     	| [Cloudwatch Rules](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#rules:)         	|
| Friday        	| 01:00:00 GMT 18:00:00 Pacific TIme 6 PM Pacific Time 	| Pivot Lambda                             	| [Cloudwatch Rules](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#rules:)         	|
| Friday        	| 02:00:00 GMT 19:00:00 Pacific TIme 7 PM Pacific Time 	| AWS Glue Crawler (Post-Processed Bucket) 	| [AWS Glue Crawler](https://console.aws.amazon.com/glue/home?region=us-east-1#catalog:tab=crawlers) 	|
| Friday        	| 00:00:00 GMT 17:00:00 Pacific TIme 5 PM Pacific Time 	| Phone Number Lambda                      	| [Cloudwatch Rules](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#rules:)         	|