### Operating Instructions:
Open the app and then sign up for an account for the app or log in to the app using your existing account.
To log in to the app, you will need to put your email address and password that was set up earlier when you signed up.
There are four buttons at the bottom navigation bar of the screen after you log in to the app. The first one will take you to the calendar page where you can find all the deadlines shown on the calendar. The second one will take you to the course page where you can add courses and review the course you have. The third one will take you to the notification page. On this page, you can find all the assignments that will be due in one day. The last one will take you to the setting page where you can log out of the app.
### Build Instructions:
This app stores the data using the real-time database in the Firebase console. To make the database scalable, we decided to store the data using the user email as the key to identify the user and then make the data model to store the user profile information and one ArrayList to store the course data model. In the course data model, there is course information and assignments that belong to the course which will be stored as an assignment data model in an ArrayList.
This app uses a layered structure to make the application more organized. The data layer will only provide methods to get data from the database and store the data in the database. The logic layer will use interfaces to get data from the data layer and then convert the data type to meet the frontend requirements. The logic layer will also operate the command from the front end and then do the operation to the data. The UI layer will display the from the logic layer and pass the operation command to the logic layer and make the interface more comfortable for users.
### Dependencies:
flutter_login version 4.1.1 is used for implementing login screens and forms in Flutter applications.
flutter_bloc version 8.1.2 is used for implementing the BLoC (Business Logic Component) architecture pattern in Flutter applications.
A Flutter SDK version flutter is required for building Flutter applications.
cupertino_icons version 1.0.2 is used for accessing the Cupertino Icons font in Flutter applications, for iOS style icons.
faker_dart version 0.1.3 is used for generating random data in Flutter applications.
equitable version 2.0.3 is used for implementing value equality for classes in Flutter applications.
animated_splash_screen version 1.3.0 is used for adding animated splash screens to Flutter applications.
firebase_core version 1.24.0, firebase_database version 8.1.1, firebase_core_platform_interface version 4.5.1, firebase_storage version 10.3.11, firebase_auth version 3.11.2, and cloud_firestore version 3.5.1 are all Firebase dependencies used for integrating Firebase services such as database, storage, authentication, and cloud firestorm into Flutter applications.
syncfusion_flutter_calendar version 21.1.41 is used for adding calendar functionality to Flutter applications.
dropdown_textfield version 1.0.8 and dropdownfield version 1.0.3 are used for adding dropdown fields to Flutter applications.
flutter_slidable version 3.0.0 is used for adding slidable widgets to Flutter applications.
flutter_datetime_picker version 1.5.1 is used for adding date and time pickers to Flutter applications.