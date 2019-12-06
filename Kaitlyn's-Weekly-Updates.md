**December 6**

This week we prepared for our presentations. We hope to add a few features like notifying the user that a coupon is expired and we also are going to clean up our webpages to make them more appealing. 


**November 22**

This week I worked on the gallery page of our website and researched how to notify users that they are uploading an already expired coupon. We also worked on our presentation and poster this week. The only problem I can see us having is incorporating our SQLite database by the time of our final presentations. 

**November 15**

This past week I was able to upload images successfully to our webpage and upon submit, our OCR program runs and our webpage shows the users the specific expiration date, start date, and store name. I also created a webpage that has an input form if there is a problem with our OCR program. I came across an API that I implemented that allows users to add events to their already existing calendars like Google Calendar. I made it so that upon clicking the button the information is already uploaded into the text boxes of the add Event page so all the user has to do is click save. In preparation for our presentation, I took some time to work on our formatting of the webpage. 

For the next sprint, we are going to incorporate a database (most likely SQLite) that will allow users to delete coupons after the expiration date or if they no longer want that coupon in their gallery. I also need to come up with a way to store the information we receive from the user (when our OCR program does not work) to allow them to add these coupons to the calendar. These are the problems we will face next sprint. 

**November 8**

This week I redid our website completely using Python, Flask, HTML, and CSS. I made a new webpage that allows users to upload their images of coupons, be prompted to a successfully uploaded image page, and view them in a gallery type of format on a different page. I am working on the button that will allow users to prompt our OCR program and I am also working on storing these images within a user's already existing calendar (Google Calendar,ical,yahoo calendar, etc...). I ran into a ton of errors this past week so most of my time was spent on debugging and I hope to add more features in the days leading up to our sprint review on Thursday.

**November 1**

This week I made it so that our OCR program returns the same format of the date for each type of coupon. I will continue working on the image upload and calendar pages this upcoming week. We are still working on our Flask and React error so that will be our main focus of this sprint. 


**October 25**

This week I added more keywords to our OCR program so that our program can recognize the expiration date and store name for various types of coupons. We went from having 3 keywords to 8. We also addressed the situation of if our OCR program fails to recognize any text. In this case, the user will be prompted to add the store name and expiration date manually. With all of the various coupons and keywords, the user has the option to review the information to make sure it is correct or change the information to fix any errors. Another thing I kept in mind when creating this program is the most common ways that users will upload images, i.e. from a mobile app, email, Groupon, an actual picture using a camera app, and the actual store site. Therefore, I took coupons with the working keywords to make sure the OCR program could recognize text from these different sources. 

I also continued working on the image upload web page that allows users to browse for an image of a coupon and upload it to a server. We are still working on having our React files communicate with a Flask server, but we have made progress to fix our errors. We knew we would run into problems at this stage as this is new to us, so this is the only stage where we are having problems. 

I also changed the formatting of our calendar web page. We hope to continue adding features to this page in the next sprint, such as a popup window that will appear when clicked on a specific date to showcase what is on that day. 


**October 11** 

This week I finished setting up the coupon upload web page that allows users to browse for an image of a coupon. The web page shows the progress of the upload in a progress bar and this bar goes back to 0 after 10 seconds, allowing users to upload another image to the server I created using the Express framework. Error messages will occur if there is a problem connecting to the server or if the user clicks upload without selecting an image. Once a file is uploaded to the server, there is a "File Uploaded" display and the user can preview the image below the progress and browse bar.   

I will continue working on solving the server issue and getting Flask and React to work together for the next week. This is the only problem/error as of now that we have encountered. 



**October 3**

I have been working on creating an upload button on our React web app. Once this is done we can start creating a database that stores these images during our meetings. I will also add more keywords so that our OCR program can return valid expiration dates for more coupon types.

One problem that I have run into is most tutorials are using MongoDB and we have decided to use MySQL, so hopefully, we can find some websites that help us with the initial steps of creating a database with images. Getting this step is our main focus for the duration of Sprint 2.       

**September 27**

This week I created a calendar web app with React that will be a crucial part of our project in the upcoming sprints. The calendar as of now is only for the year 2019, but we hope to add more features (like more years, formatting, etc.) as the weeks progress. One feature that I will work on this week regarding React is having a button that will allow a user to upload an image. 

I also made our OCR python program recognize and identify the store name and expiration date for three different styles of coupons (coupons that have the expiration date preceded by VALID, from, and Expires). Since the recognition is not always accurate, I added a feature where the user can check the information returned and make any changes that are needed if the recognition was not accurate. I will add more keywords that will allow more coupons to be stored and continue testing different coupons over the upcoming weeks.  

Our main focus for sprint 2 is to start working on our database and storing our images of the coupons. This will be the most difficult part of our project, because we do not remember much from our Database class and will have to research more about using MySQL with images.  

**September 20**

For this week, I tested a variety of different coupons into the Python OCR program. I created a list of keywords that precede dates, such as "Only", "Valid through", "Expires." This will be helpful when we get into storing our coupons in the database and placing the coupons on the right date in the calendar view of our web app. We ran into issues with React as no one in our group has a lot of experience with this library, but we have found some tutorials that have been helpful. We will continue working on our Python program and getting a basic calendar view with React for our presentation next Thursday. 


**September 12**

This week was focused on downloading the appropriate libraries for optical character recognition in Python and researching how Python, MySQL, and React work together. As of now, I have created a basic Python program that is able to read the text embedded in images of coupons. This is a major aspect of our project, but we still need to figure out how to identify the different parts of the text (expiration date, store name, discount amount) and the best way to store the text and images in our MySQL database.   

We have figured out that this program and the recognition is not 100% accurate. Therefore, over the weekend, I plan to gather a large number of different styled coupons from various stores in order to test which coupons work with our program and identify why others do not work. The goal of next week is to make our program more precise by identifying key words like EXPIRES, VALID TILL, USE UNTIL, etc., that will locate the expiration date on the coupons. We can then use a similar process to locate the discount amount by searching for the dollar sign or the percent sign. I also plan to experiment with React to see if users can directly take a photo within the web app in order to make importing the image files easier. 

An issue that we might come across in the near future is identifying the store name, since our program returns most of the text from the image file. Difficulty with downloading the appropriate software and libraries needed for our code to run properly is another possible speed bump. 