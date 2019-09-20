September 20

For this week, I tested a variety of different coupons into the Python OCR program. I created a list of keywords that precede dates, such as "Only", "Valid through", "Expires." This will be helpful when we get into storing our coupons in the database and placing the coupons on the right date in the calendar view of our web app. We ran into issues with React as no one in our group has a lot of experience with this library, but we have found some tutorials that have been helpful. We will continue working on our Python program and getting a basic calendar view with React for our presentation next Thursday. 


September 12

This week was focused on downloading the appropriate libraries for optical character recognition in Python and researching how Python, MySQL, and React work together. As of now, I have created a basic Python program that is able to read the text embedded in images of coupons. This is a major aspect of our project, but we still need to figure out how to identify the different parts of the text (expiration date, store name, discount amount) and the best way to store the text and images in our MySQL database.   

We have figured out that this program and the recognition is not 100% accurate. Therefore, over the weekend, I plan to gather a large number of different styled coupons from various stores in order to test which coupons work with our program and identify why others do not work. The goal of next week is to make our program more precise by identifying key words like EXPIRES, VALID TILL, USE UNTIL, etc., that will locate the expiration date on the coupons. We can then use a similar process to locate the discount amount by searching for the dollar sign or the percent sign. I also plan to experiment with React to see if users can directly take a photo within the web app in order to make importing the image files easier. 

An issue that we might come across in the near future is identifying the store name, since our program returns most of the text from the image file. Difficulty with downloading the appropriate software and libraries needed for our code to run properly is another possible speed bump. 