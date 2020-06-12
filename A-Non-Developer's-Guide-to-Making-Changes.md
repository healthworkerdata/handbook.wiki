# A non-developer's guide to making changes

In this example, I'll fix a typo in the survey text, but you can follow these same steps for any change to the survey.

1. Go to the `survey-app` repo on Github: [https://github.com/healthworkerdata/survey-app](https://github.com/healthworkerdata/survey-app). 


2. Change to the `development` branch. 
![Change to development](https://user-images.githubusercontent.com/41969823/84508163-e590e300-ac8f-11ea-9f2c-7956d8eb5ceb.gif)


3. Navigate to the file that you need to change. 
![Navigate to your file](https://user-images.githubusercontent.com/41969823/84508257-05280b80-ac90-11ea-8e60-19660d78fa9d.gif)


4. Click the edit icon in the top right corner.
![Edit](https://user-images.githubusercontent.com/41969823/84508268-08bb9280-ac90-11ea-845f-c83070f9f251.gif)


5. When you're done editing, scroll to the bottom of the page and add a commit message describing your changes. Make sure you're still on the development branch, then hit "Commit changes"
<img width="905" alt="Screen Shot 2020-06-12 at 9 08 09 AM" src="https://user-images.githubusercontent.com/41969823/84508615-8d0e1580-ac90-11ea-93a0-c79ed793921c.png">


6. Now you're back on the main page. Switch back to development again. You should see your commit listed at the top!
<img width="902" alt="Screen Shot 2020-06-12 at 9 13 31 AM" src="https://user-images.githubusercontent.com/41969823/84508676-a911b700-ac90-11ea-8a3f-16cbbe4d7967.png">

7. You should see a yellow dot next to the commit. Github is now running several checks to make sure we didn't break anything. If it fails one of the checks, it won't let you merge the changes. This should prevent a situation where a broken survey goes live! You can click though to watch the checks run:

![watch checks run](https://user-images.githubusercontent.com/41969823/84509442-b24f5380-ac91-11ea-9f5c-df9f242edf87.gif)


8. Once the yellow dot turns into a green check, visit the [development site](https://hcda-survey-app-dev.herokuapp.com/). Make sure your changes appear.
<img width="907" alt="Screen Shot 2020-06-12 at 9 22 47 AM" src="https://user-images.githubusercontent.com/41969823/84509107-410fa080-ac91-11ea-9ab5-dc893e1d9c12.png">


9. Make a pull request. This is a request to merge one branch of changes into another. In this case, we want to merge the development branch into master, which will make our changes go live on the production site. When you open the pull request, you'll see another set of yellow dots. Github is now running a second set of checks, including verifying that we aren't missing any translations. 
![Open pull request](https://user-images.githubusercontent.com/41969823/84509458-b8453480-ac91-11ea-8b89-b4718f7b7221.gif)


10. When the checks turn green, click "Merge Pull Request" and "Confirm Merge"!
![Merge Pull Request](https://user-images.githubusercontent.com/41969823/84509464-bb402500-ac91-11ea-90e9-c7063e416bca.gif)


11. Go check the [production site](http://hwda-form-app.s3-website.us-east-2.amazonaws.com/) to see your changes.