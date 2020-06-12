### 1. Open Tableau Desktop
### 2. Click 'Connect to Athena' on the left panel
### 3. Add these configs for accessing production data (live data)
Server: `athena.us-east-1.amazonaws.com`
S3 Staging Directory: `s3://prd-survey-query-results/` 
Access Key & Secret Access Key: You need to grab these AWS Keys from Farooq. They should be your own user keys that gives you the right permissions to trigger Athena. It may take a few tries to adjust the policy just right. 
![Athena configs](https://p23.f4.n0.cdn.getcloudapp.com/items/4gujx525/Image%202020-06-11%20at%2011.47.05%20PM.png?v=94d70f1185766f10dd9b85506b33909b)
### 4. When you log in, it automatically starts a query to fetch data from Athena
### 5. On the left panel, choose `AwsDataCatalog` for catalog, and `survey_results` for database
![catalog and database](https://p23.f4.n0.cdn.getcloudapp.com/items/WnubEwkr/Image%202020-06-11%20at%2011.51.43%20PM.png?v=70eb7251b55742031d087dab384035dd)
### 6. Choose `prd_post_processed` table 
![prd-post-processed](https://p23.f4.n0.cdn.getcloudapp.com/items/v1uemALv/Image%202020-06-11%20at%2011.52.50%20PM.png?v=a3dd6918f2c5ddbc5fd0aabc3cd5ac2a)
### 7. Clicking the button next to the table label will open this view where you can see the full data
![data-sample](https://p23.f4.n0.cdn.getcloudapp.com/items/DOuAvj4X/Image%202020-06-11%20at%2011.54.27%20PM.png?v=60bb2267d48b83eeb8f3db04839f54f6)