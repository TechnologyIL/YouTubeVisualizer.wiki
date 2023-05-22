Long User Manual: 

Upon launching the main window, you will be greeted by the user interface menu. 
The primary input area will be visible, where you are required to enter your first and second API keys. 
Getting the YouTube API key -  
Step 1: 
Log in to Google Developers Console (https://console.cloud.google.com/) 
 
Step 2:  
Now, you have to create a new project on the developer console. To create a new project, click on the dropdown menu at the 
top of the page labeled “Select a project”. 
Then click “New Project“, and enter the project name, select your organization (if applicable), and then click “Create“. 
 
Step 3: 
Once your project is created, you'll need to enable the YouTube Data API in order to access its functionality. 
To do this, go to your project and click on the “APIs & Services” menu on the left-hand side of the console. 
From here, click the “Enable APIs and Services” button. 
Then look for “YouTube Data API V3”. You can either search it from the search box or simply scroll down. 
Up next, click on the “YouTube Data API V3” API and click the “Enable” button. 
 
Step 4: 
After enabling the API, you'll need to create credentials to authenticate your application when it makes requests to the API. 
To create credentials, click on the “Create credentials” button on the API Dashboard page, and 
select “YouTube Data API v3” from the dropdown menu.  
Then, choose “Public data” and click on “Next”. 
Then it will take around 2-3 seconds and you'll get your API key. Once the API key is 
generated, copy it and paste it into the YTV program. 
After copying the API key, click on “Done”. This will enable YTV to access the YouTube API and make requests.
 
credit: https://docs.themeum.com/tutor-lms/tutorials/get-youtube-api-key/ 
 
 
Here are a few things to keep in mind regarding the YouTube API in the program: 
 
1) The program asks for two API keys, but you can enter the same API key in both input fields. 
 
2) If you want to use two API keys, you can create two different email accounts and generate two separate API keys.  
 
3) Even if the program is given a valid API key, it can stop working because the API has a limit of 10,000 requests per day. 
 
Once you have entered your API keys, click the “Set Your API“ button to save them. 
Next, press the “Next“ button to proceed. You will now have the option to specify the number of videos per channel and the number of YouTube searches. 
The “number of YouTube searches“ refers to the number of search terms you wish to explore. 
The “videos per channel“ parameter determines the maximum number of latest videos to be retrieved from each discovered channel. 
After entering these values, click the “Submit“ button, followed by the “Next“ button. 
In this step, you can input your desired YouTube search terms into the text box. 
After entering each search term, click “Submit“. Repeat this process until you have submitted all your desired searches, matching the count 
specified in the “number of YouTube searches“ input. 
Then, press “Next“. 
You now have the option to either press “Start“ to initiate the program or “Reset“ to return to the first tab and re-enter the information. 
If you choose to click “Start“, the program will begin execution, which may take some time. 
Please refrain from closing the program while it is running. 
To track the program's progress, refer to the progress bar at the bottom of the window. 
Additionally, the bottom text box will provide real-time updates on the program's activities and any encountered errors. 
Upon successful completion, the program will display the message: “The program has finished collecting all the data and processing it“. 
 
Once the program has finished running, it will create a file containing all the collected information. 
Each time you run the program, the file number will increment (1, 2, 3, and so on). 
To locate the file, access the program menu on the left side of the main screen and click the “Open File Location“ button. 
The folder with the highest number corresponds to the data from the most recent successful run of the program. 
 
 
On the left-hand side, you will find the program menu offering the following options: 
 
1) Data Analysis 
Within this window, you can effortlessly specify the folder number you wish to analyze. 
Simply click the “Open Dialog“ button and input the desired number. 
The program provides built-in tools for basic analysis, and for more comprehensive analysis, you can utilize the Excel and SQLite 
files located within the program's created folder.  
 
The available analysis options are as follows: 
 
 - Views VS Brightness 
This option displays a graph illustrating the relationship between the number of views a video received and the brightness of its thumbnail. 
 
 -  Most Common Colors 
For each of the ten most common colors used, this option generates a pi graph showcasing the most common colors used. 
 
 - Best Length Of Title 
A 3D graph depicts the correlation between the number of words in the video title, the number of letters in 
the title, and the corresponding number of views. 
 
 - Best Duration For Video 
This graph explores the relationship between the duration of a video and the number of views it garnered. 
 
 - Subscriber Count Graph 
This analysis option presents a graph plotting the subscriber count of a channel against the number of views received on its video. 
 
 - Likes Graph 
A graph is generated to illustrate the correlation between the number of likes a video received and its respective number of views. 
 
 - Tags Graph 
This graph showcases the relationship between the number of tags associated with a video and the number of views it accumulated. 
 
 - Best Date Menu 
This option provides two graphs. The first graph compares the release date of videos to their corresponding number of views, while 
the second graph compares the time of day the videos were released to the number of views. 
 
These analysis options allow you to gain valuable insights and draw correlations from various aspects of your video content. 
 
2) Manage Databases 
This window enables easy management of the program's created databases. 
You have various options such as combining multiple databases, removing duplicate rows, exporting the database to Excel, and obtaining a 
quick overview of the total number of rows in the database. 
By default, the selected database for management is from “Open Dialog 1“. 
However, the “Combine Databases“ function allows you to select additional databases through “Open Dialog 2“ and seamlessly 
merge them into one comprehensive database. 
 
3) Open File Location 
Clicking this option will open the file location where the program saves all its files and documents. 
 
4) About TechnologyIL 
Selecting this option opens a window providing information about TechnologyIL. 
 
5) Documentation 
By choosing this option, a window will open with a list of buttons, each containing specific documentation for your reference. 
 
 
Additionally, the user interface offers the following options for customization: 
Appearance Mode - Light, Dark, System. 
UI Scaling - 90%, 100%, 105%. 
 
 
Here are some troubleshooting tips for the program: 

1) Make sure you are using a valid API key for the YouTube API, and it is the official API key from Google. 
 
2) Even if the program is given a valid API key, it can stop working because the API has a limit of 10,000 requests per day. 
 
3) Ensure that the number of videos per channel is not more than 49 because that is the API limit. 
 
4) Make sure you are connected to the internet. 
 
5) Do not ask for too many searches, as the YouTube API you provided will run out of requests, causing the program to stop. 
 
6) Do not ask for too many searches or videos per channel, as the YouTube API you provided will run out of 
requests, causing the program to stop. 
 
7) If you spam press the start button, the program will crash. 
 
8) If a message box opens, it will tell you what the issue is with what you are doing, and you can use that to troubleshoot. 
 
9) Sometimes, if you are having an issue with the program, the error message will be in the main message box in the 
center of the program.  
 
 
 
By Technology IL 
 
 
 
