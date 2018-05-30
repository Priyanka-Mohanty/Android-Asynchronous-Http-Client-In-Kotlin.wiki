Welcome to the Android-Asynchronous-Http-Client-In-Kotlin wiki!


# Android-Asynchronous-Http-Client-In-Kotlin
Implementing Android Asynchronous Http Client in Kotlin using Loopj library

### Introduction:

Loopj is an Android library for making asynchronous HTTP requests. I like it for its ease of use and simplicity. Created by James Smith, it's also known as "Android Asynchronous HTTP Client", and it's used by companies like Instagram, Pinterest, and many others. It's a good entry point to the world of HTTP libraries, and will help you understand important concepts very easily.

To learn to use this library, we are going to create MovieTrivia, a simple app that connects to a web service to retrieve information about movies or TV shows and displays this information to the user.

## 1. Setup
To start, create a new Android Studio project, with an empty activity. To include Loopj, copy the dependency from the official website. You can find the dependency under the "Installation and basic usage" section of the website (or just copy the string below). 

#### **1 compile 'com.loopj.android:android-async-http:1.4.9'**

The message "Sync Now" will pop up in the upper right-hand corner. Click it so Gradle will download the library and make it available to your project.

Because the app will connect to the internet, we must declare the appropriate permission for the user to authorise. Open your AndroidManifest.xml file and, just before the application tag, write:

**#### 1 <uses-permission android:name="android.permission.INTERNET"/>**

Now you are ready to start using Loopj in your app.

## 2. Implementation
We are going to create the simplest possible user interface: just a TextField to enter a search term, a Button to do the search, and a TextView to show the results. Open activity_mail.xml and add the required UI components as shown below.

![](https://raw.githubusercontent.com/Priyanka-Mohanty/Android-Asynchronous-Http-Client-In-Kotlin/master/Screenshot_20180530-121011.png)

![](https://raw.githubusercontent.com/Priyanka-Mohanty/Android-Asynchronous-Http-Client-In-Kotlin/master/Screenshot_20180530-121015.png)
