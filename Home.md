# BrainShare Developer's Documentation
## Introduction:
BrainShare is an educational social media application with integrated AI capabilities. This documentation aims to serve as a guide for developers and users to understand the key components and features of BrainShare, and the overall architecture and technologies used.
### FrontEnd:
For the frontend of BrainShare, we utilized [Thunkable](https://docs.thunkable.com/) as our UI design tool, which is a no-code app builder that generate React Native code while allowing developers to seamlessly integrate UI elements with functionality. By utilizing block-coding, we are able to send/retrieve information to/from our backend FireBase RTDB], to facilitate data interchange in real time.

**Major Components of the FrontEnd:**
BrainShare's FrontEnd can be organized into several key components, these are components for messaging and AI messaging screen which are the most complex, "Text Input", "Send Button", "Back Button", and "Incoming/Outgoing Labels".

The **Text Input** serves as the user interface element where users can compose and input text messages for their conversations. Upon pressing the Send Button, the text entered into the Text Input will be transmitted to the Firebase backend, ensuring the input is not an empty string. Notably, the vertical position (y value) of the Text Input adjusts dynamically based on the length of the messages displayed on screen. <br>
![Text](https://github.com/maxKrusz/BrainShare/assets/98424311/5d7f7f27-3f6d-4e68-b4c1-5bab27bb153a)

The **Send Button**, when activated, transmits the content of the Text Input to the Firebase backend, provided the input is not an empty string. Additionally, the vertical position of the Send Button dynamically adjusts based on the length of the messages currently visible on the screen. <br>
![send](https://github.com/maxKrusz/BrainShare/assets/98424311/81f360db-412a-419b-9791-69a9e1bad54a)

The **Back Button**, when clicked, facilitates navigation back to the profile screen. Similar to other elements, its vertical position adjusts dynamically based on the length of the displayed messages. <br>
![back](https://github.com/maxKrusz/BrainShare/assets/98424311/152cd67a-7f98-471f-a83d-a9f19e96ddfe)

The **Incoming/Outgoing Labels** serve as visual representations of received and sent messages by the current user. Emulating the appearance of speech bubbles in typical texting apps, these labels display text sourced from the Firebase backend, whether loaded in, updated, or sent. Their dynamic sizing and positioning are designed to accommodate the content they display while avoiding overlap, ensuring optimal visibility. <br>
![Labels](https://github.com/maxKrusz/BrainShare/assets/98424311/f36aa9c9-9562-4f5f-8462-3a067516f41a)

**Minor/Rest of the Components of the FrontEnd:**
We separate the Sign In, Sign Up, Profile Screen, File Upload, UserSearch, And FriendSearch, as our more simple UI. These screens consists of the same text boxes, buttons as described above. The primary usage of these UI elements are to navigate to different pages. For search, we simply have a list that retrieves data from the backend.

![image](https://github.com/maxKrusz/BrainShare/assets/90417966/d4917d38-cd46-49f8-ae90-18494305984c)



### BackEnd:
For the Backend of BrainShare, we utilized [FireBase RTDB](https://firebase.google.com/docs) as our backend management tool, data from our frontend (messages, images, user info) is stored and retrieved to/from this database. We chose to utilize FireBase RTDB due to it's simplicity and schema-less design.

**Major Components of the BackEnd:**
BrainShare's BackEnd can be organized in these key components, these are components for messaging and AI messaging screen which are the most complex, "Message List Initialization", "Loading Messages", "Sending Messages", and "Continuous Update Loop".

The **Message List Initialization** component begins by checking the existence of message list variables within the Firebase backend directories, specifically under the paths users/<current user ID>/messages/<outgoing user ID>/message list and users/<outgoing user ID>/messages/<current user ID>/message list. If these variables are not found, the system creates the necessary lists. For users/<current user ID>/messages/<outgoing user ID>/message list, a single string element is initialized, reading "0Welcome to direct messages!" indicating an outgoing message. Similarly, for users/<outgoing user ID>/messages/<current user ID>/message list, a single string element is created as "1Welcome to direct messages!" signifying an incoming message. This proactive approach ensures the presence of essential lists and their initialization with welcoming messages if they were not initially present in the Firebase backend. <br>
![image](https://github.com/maxKrusz/BrainShare/assets/98424311/cc0d7b56-6902-403d-9dca-3dfa6b996c0f)


The **Loading Messages** component begins by initializing a local variable, tempMessageList, by retrieving data from the Firebase cloud variable located at users/<current user ID>/messages/<outgoing user ID>/message list. Subsequently, the system processes each message within tempMessageList. For every message, the system splits it into its first character and the remaining characters. Based on the first character, labels are dynamically created: "0" designates outgoing messages, resulting in the cloning of an outgoing message label, while "1" signifies incoming messages, prompting the creation of an incoming message label. This iterative process ensures the proper representation and display of messages within the application. <br>
![image](https://github.com/maxKrusz/BrainShare/assets/98424311/eac7336f-48b2-4b79-be41-f0640697dfaa)

The **Sending Messages** component for example works when a user sends a message, they input text into the designated text input and then click the send message button. Subsequently, the application appends the string "0<desired message text>" to both the local and cloud lists (users/<current user ID>/messages/<outgoing user ID>/message list). Additionally, the string "1<desired message text>" is appended to the cloud list (users/<outgoing user ID>/messages/<current user ID>/message list). This ensures synchronization between the local and cloud representations of the conversation. As a visual feedback, an outgoing message label is cloned and displayed on the screen, positioned appropriately in the conversation flow. <br>
![image](https://github.com/maxKrusz/BrainShare/assets/98424311/8f67c54a-733f-4e95-a639-6a07da1a9df6)

The **Continuous Update Loop** component uses a "Check for Updates" function which operates within a perpetual loop, executing every half second. Within this loop, it assesses whether the local variable tempMessageList differs from the cloud variable located at users/<current user ID>/messages/<outgoing user ID>/message list. In the event of inequality, updates are appended to the tempMessageList, ensuring the synchronization of messaging data between the local and cloud environments. <br>
![image](https://github.com/maxKrusz/BrainShare/assets/98424311/6478e987-1fa5-4033-8e79-d44269dc721b)

The **Scroll Function** is rather simple, all it does is update the position of the text input, send button, and back button. <br>
![image](https://github.com/maxKrusz/BrainShare/assets/98424311/1aadb36b-96b9-4b48-8c91-bd016d235c0b)


**Minor/Rest of the Components of the BackEnd:**
These are the rest of the backend components.

**Sign In Screen**
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/f35d84a4-71ea-41e1-b76a-d52a61263b72)

**Sign Up Screen**
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/4d9d84d3-47af-4423-9418-6a7a3d1a94df)

SignIn Function: Authenticates user input by sending it to Firebase, displaying errors (e.g., incorrect password or email) on an error label. Ensures the existence of user objects in Firebase's Realtime database; creates them if absent.

Signup Function: Utilizes Firebase's signup function in Thunkable to process user input. Optionally stores user information on the device using variables for email and password.

Navigation:
There is also a button (GoToLoginButton) that, when clicked, navigates the user to the Sign-In screen, 

**Profile Screen**
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/6e5c1480-e8bb-45e8-80ba-3ca36bacb2ee)
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/23d4d14b-5703-4c73-adce-4bc9d2484bf0)
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/15445d5f-f491-46d2-8b4c-006e70ccff84)
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/144fd611-4761-423e-92a7-62ef5b9757f8)

Add Friend Functionality:
When the 'AddFriendButton' is clicked, if the app is in debug mode, it calls testAddFriend. Otherwise, it runs addFriend.
The addFriend function appends to the friendIdList and updates a cloud variable to indicate the friendship.
After adding a friend, the 'AddFriendButton' becomes invisible, the 'RemoveFriendButton' becomes visible, and a message indicating the friend was added is displayed.

Remove Friend Functionality:
When the 'RemoveFriendButton' is clicked, if in debug mode, it calls testRemoveFriend. Otherwise, it runs removeFriend.
The removeFriend function removes an item from friendIdList and updates the cloud variable to reflect the change.
It toggles the visibility of the 'AddFriendButton' and 'RemoveFriendButton' and sets a message about the removal.

Navigation:
Clicking on 'All_ScreenButton', 'File upload button', or 'GoToLoginButton' navigates to the respective screens.

Load Elements:
When the Profile Screen opens, it runs loadElements.
If viewUser is not null, it makes certain elements visible based on the user context (own profile vs. other user's profile).
It also adjusts the visibility of 'AddFriendButton' and 'RemoveFriendButton' based on whether the user is in the friendIdList.

Navigation:
Depending on the previousScreen, it navigates to 'Friend management' or 'User Search'.
There are also buttons for navigating to 'Messaging screen', 'Friend management', and 'User Search'.

Profile Information:
Functions getProfileInfo and testGetProfileInfo fetch and display the user's first and last name or set an error message if the process fails.
The updateName and testUpdateName functions allow for updating the user's name and setting a success or failure message.

Sign-Out Functionality:
The 'SignOutButton' triggers a Firebase sign-out process, resets various app variables, and navigates back to the Sign-In Screen.

**File Upload Screen**

![image](https://github.com/maxKrusz/BrainShare/assets/90417966/beb76987-93e2-4449-8865-95d7e0ed20c6")

File Upload Initialization:
When the 'File Upload' screen opens, it sets 'Image1's Picture' to a cloud variable path, which is constructed using the user ID and a 'files' directory. This indicates the location where the file will be stored or referenced in the cloud.

Upload Button Functionality:
When the 'UploadButton' is clicked, it initiates a process to select a file from the device.
If a file is successfully chosen (not cancelled), it proceeds to upload the file.
If there is no error, it uploads the file and retrieves a URL to the uploaded file.
After successfully uploading the file, it sets the same cloud variable to the URL of the uploaded file.
It also updates a value in 'fileupload' in 'Table 1' under 'Images', storing the file information in a database.
Finally, it sets 'FileList's items to a list of values in 'fileupload', which updates a list or gallery view with the new file.

Error Handling:
If there is an error in selecting the file or the upload process, it sets labels ('Label6' or 'Label8') to display an error message.

Profile Navigation:
When the 'ProfileButton' is clicked, it navigates the user to the 'Profile Screen'.

**Friend Management Screen**
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/65214fcf-1aa5-4bb0-aed1-620e168b3ae7")
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/6d117798-c11c-4cd9-baaa-f5f4789e47ea")

Initialization:
When the Friend Management screen opens, it sets up variables for the previous screen, the view user, and the displayed user list.
If in debug mode, it runs test functions; otherwise, it retrieves the user's friends and updates the displayed list.
If the list is empty, it shows an error message.

Search and Navigation:
When the FriendSearchButton is clicked, it either tests filtering friends or applies the filter based on the search input.
Clicking an item in the friend list triggers a view or test function, and if successful, navigates to the Profile Screen.
A BackButton navigates to the Profile Screen, resetting the view user variable.

Get Friends:
The getFriends function populates the friend list from a cloud variable, which represents a database or backend storage.
The filterFriends function filters this list based on the search input.
The getViewUser function retrieves the details of a selected user, preparing to display their profile.

Test Functions:
testGetFriends, testFilterFriends, and testGetViewUser are used to validate the corresponding functionality in a controlled environment.

**User Search Screen**
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/c1c0de4a-79e6-4c2f-bb4a-6a4523cfef79")
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/80ae31a8-fc4a-4808-8993-f7a3514db307")
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/94cc4b84-ed00-45b7-ba80-47caf222e00a")

Search Initialization:
When the User Search screen opens, it checks for debug mode. If active, it runs test functions; otherwise, it runs the actual getUsers and setUserList functions to retrieve and display user information.
If the user list is empty, an error message is displayed.

List Item Selection:
When an item in the user list is clicked, it checks for debug mode and either tests the selection or runs getViewUser with the selected item.
If viewUser is not null, it navigates to the Profile Screen; otherwise, an error is displayed.

Search Execution:
When the SearchButton is clicked, it checks for debug mode. If not in debug mode, it checks if the search input is empty. If not empty, it filters the user list according to the search input.

Get Users:
Retrieves user information and appends it to the user list. It constructs user details using cloud variables, pulling from a database.

Filter Users:
Filters the user list based on the search input text. It inserts matching users into the displayed user list.
Test functions for these processes exist as well, verifying the logic without affecting live data.

Get User IDs:
Retrieves a list of user IDs and processes them to remove any unnecessary whitespace or delimiters, storing the result in an app variable. This might be used to populate a list of user IDs for further processing or display.

Get Selected User IDs:
Retrieves the selected user ID by performing list and string operations on the user ID list, extracting the necessary information for use in the application, for displaying a user's profile or other related data.


### Full-Stack
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/791357a1-c2ba-4231-99b6-bffa3008da55)

**Frontend: Thunkable**

The frontend is built using Thunkable, a drag-and-drop app builder that enables the creation of mobile applications. The frontend consists of several screens:
Sign-In Screen
Sign-Up Screen
Profile Screen
File Upload Screen
User Search Screen
Friend Management Screen
Messaging Screen
AI Learning Screen

**Backend: Firebase by Google**

The backend services are provided by Firebase, Google's mobile application development platform. The application uses:
Firebase Authentication: Manages user sign-in and sign-up.
Firebase Realtime Database (RTDB): Stores and syncs data in real-time.

**Integration with External API:**

ChatGPT API: An external API, providing AI functionalities, such as chatbot services, to the application.

### Schema:
![image](https://github.com/maxKrusz/BrainShare/assets/90417966/bf4f4f54-9417-4803-ae11-22819d921fcc)

Top-Level Definition:
$schema: Specifies the version of the JSON schema specification.
type: Defines the data structure as an object.

GPTKey Property:
GPTKey: A property to store an API key or token for authentication purposes.

Users Property:
users: An object that defines user data.
patternProperties: Uses a regular expression to match user ID keys.
properties for each user:
firstName: A string representing the user's first name.
lastName: A string representing the user's last name.
friends: An array of strings, representing user IDs of the user's friends.
required: The fields firstName, friends, and lastName are required for each user object.

Messages Property:
messages: An object intended to store messages.
patternProperties: Similar to users, it matches keys for individual message objects.
Each message object has:
current message: A string representing the most recent or current message.
message list: An array of strings, representing a history of messages.
required: The field message list is required within each message object.

Top-Level Required Fields:
required: At the top level of the schema, GPTKey and users are required fields.
