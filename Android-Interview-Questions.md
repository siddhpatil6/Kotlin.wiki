**what is android?**
* Open source OS
* based on linux kernal-(not linux os)
* NOT programming language

**what is Intent?**
* It is messaging object.
* It uses when you want to pass **data** from one screen to another.

<br>**Types -**
1. Explicit
   Where you have to specify target component.
   ex. Intent i=new Intent(ActivityOne.this,ActivityTwo.class)
2. Implicit-
  where you dont have to specify target component,System specifies what action has to be done.
    ex - Intent chooser=Intent.createChooser(send,title)

**What is ANR?**<br>
When the application tries to run a long operation on the main thread, but gets no response after a long time.

**which are orientations?**
* vertical
* Horizontal

**What is ADB(Android Debug Bridge)?**<br>
It provides a connection between System and Emulator.

**What Android Architecture Consist of?**
* Android Architecture - Camera Calculator
* Framework - Content Provider ,View System,Managers-(Activity,Location,Package,Notification)
        
* Libraries - 
* Linux Kernal

**Difference between Activity and Service?**<br>
* Activity -Runs always on Foreground
* Service -Runs on Background,Useful to run the long process.

**what is Manifest File?**
* Play important role in app
* where we declare all permissions-location, internet.
* declare all Services
* declare all Activities

**which api you worked on?**
* Analytics
* Cloud Messaging
* Authentication
* Realtime Database
* Storage
* Performance Monitoring
* Remote Config
* Test Lab
* Sign in with Google
* Maps
* Places
* cleverTap

**Difference between ArrayAdapter and BaseAdapter.**
* **BaseAdapter** as the name suggests, is a base class for all the adapters.
* When you are extending the Base adapter class you need to implement all the methods like getCount(), getId() etc.
* **ArrayAdapter** is a class which can work with array of data. You need to override only getview() method.
* **ListAdapter** is a an interface implemented by concrete adapter classes.
* BaseAdapter is an abstract class whereas ArrayAdapter and ListAdapter are the concrete classes.
* ArrayAdapter and ListAdapter classes are developed since  in general we deal with the array data sets and list data sets.

**Difference between RecyclerView and ListView?**<br>
RecyclerView was created as a ListView improvement, so yes, you can create an attached list with ListView control, but using RecyclerView is easier as it<br>

Reuses cells while scrolling up/down - this is possible with implementing View Holder in the listView adapter, but it was an optional thing, while in the RecycleView it's the default way of writing adapter.
Decouples list from its container - so you can put list items easily at run time in the different containers (linearLayout, gridLayout) with setting LayoutManager.<br>
Example:
<br>
`mRecyclerView = (RecyclerView) findViewById(R.id.my_recycler_view);`<br>
`mRecyclerView.setLayoutManager(new LinearLayoutManager(this));`<br>
`//or`<br>
`mRecyclerView.setLayoutManager(new GridLayoutManager(this, 2));`<br>
Animates common list actions - Animations are decoupled and delegated to ItemAnimator.<br>

**What is RecyclerView?**

* The RecyclerView widget is a more advanced and flexible version of ListView.

**Why RecyclerView?**

* RecyclerView is a container for displaying large data sets that can be scrolled very efficiently by maintaining a limited number of views.

**When you should use RecyclerView?**

* You can use the RecyclerView widget when you have data collections whose elements changes at runtime based on user action or network events<br>

**new extended functionalities available in RecyclerView that are not directly supported by ListView as following**:<br>

* Direct horizontal scrolling is not supported in ListView. Whereas in RecyclerView you can easily implement horizontal and vertical scrolling.<br>
* ListView supports only simple linear list view with vertical scrolling. Whereas RecyclerView supports three types of lists using RecyclerView.LayoutManager. 1) StaggeredGridLayoutManager 2) GridLayoutManager, 3) LinearLayoutManager. I will give you brief introduction about all these 3 lists later.<br>
* ListView gives you an option to add divider using dividerHeight parameter whereas RecyclerView enable you to customize divider (spacing) between two element<br>

**Name 4 ways Android allows you to store data?** <br>
 Any of the following 5 possible options are acceptable:
* SharedPreferences
* Internal Storage
* External Storage
* SQLite Database
* Network connection

**What items or folders are important in every Android project?**<br>
Answer: The developer should name at least 4 of these 6 items below, as these are essential within each Android project:
* AndroidManifest.xml
* build.xml
* bin/
* src/
* res/
* assets/

**What are containers?**<br>
Containers hold objects and widgets together, depending on which items are needed and in what arrangement they need to be in. Containers may hold labels, fields, buttons, or even child containers, as examples.

**What is AIDL?**

**What information do you need before you begin coding an Android app for a client?**
You want to find out that this person will seek to truly understand what you are trying to accomplish with your app, and the functionality. The following items are good to hear:

* Objective statement or purpose of the app for the app publisher
* Description of the target audience or user demographics
* Any existing apps that it might be similar to
* Wireframes
* Artwork; The best developers will say they require the artwork to be completed before development. This avoids delays, and helps the developer understand the look, feel and branding you are trying to achieve .

**What is Service?**<br>
* A service is a component which runs in the background without direct interaction with the user
* service has no user interface, it is not bound to the lifecycle of an activity.
* Services are used for repetitive and potentially long running operations, i.e., Internet downloads, checking for new data, data processing, updating content providers and the like.<br>
**States of Services?**<br>
1. Started-
A service is started when an application component, such as an activity, starts it by calling startService(). Once started, a service can run in the background indefinitely, even if the component that started it is destroyed.
2. Bound-
A service is bound when an application component binds to it by calling bindService(). A bound service offers a client-server interface that allows components to interact with the service, send requests, get results, and even do so across processes with interprocess communication (IPC).<br>


**Differenet Type of Services?**<br>
These are the three different types of services:<br>
**1. Foreground** <br>
A foreground service performs some operation that is noticeable to the user. For example, an audio app would use a foreground service to play an audio track. Foreground services must display a status bar icon. Foreground services continue running even when the user isn't interacting with the app.<br>
**2. Background** <br>
A background service performs an operation that isn't directly noticed by the user. For example, if an app used a service to compact its storage, that would usually be a background service.
Note: If your app targets API level 26 or higher, the system imposes restrictions on running background services when the app itself is not in the foreground. In most cases like this, your app should use a scheduled job instead.<br>

**3. Bound** <br>
A service is bound when an application component binds to it by calling bindService(). A bound service offers a client-server interface that allows components to interact with the service, send requests, receive results, and even do so across processes with interprocess communication (IPC). A bound service runs only as long as another application component is bound to it. Multiple components can bind to the service at once, but when all of them unbind, the service is destroyed<br>

**LifeCycle Of Service?**<br>
![](https://www.tutorialspoint.com/android/images/services.jpg)<br>

**What is BroadCast Reciever?**
* Broadcast Receivers simply respond to broadcast messages from other applications or from the system itself. These messages are sometime called events or intents
**to make BroadcastReceiver works for the system broadcasted intents** −
* Creating the Broadcast Receiver.
* Registering Broadcast Receiver

**Creating the Broadcast Receiver**
* A broadcast receiver is implemented as a subclass of BroadcastReceiver class and overriding the onReceive() method where each message is received as a Intent object parameter.

`public class MyReceiver extends BroadcastReceiver 
 {`<br>
   `@Override`<br>
   `public void onReceive(Context context, Intent intent) {`<br>
      `Toast.makeText(context, "Intent Detected.", Toast.LENGTH_LONG).show();`<br>
   `}`<br>
`}`<br>
**Registering Broadcast Receiver**<br>
An application listens for specific broadcast intents by registering a broadcast receiver in AndroidManifest.xml file.<br>
`<application`
   `android:icon="@drawable/ic_launcher"`
   `android:label="@string/app_name"`
   `android:theme="@style/AppTheme" >`
   `<receiver android:name="MyReceiver">`
   
      `<intent-filter>`
         `<action android:name="android.intent.action.BOOT_COMPLETED">`
         `</action>`
      `</intent-filter>`
   
   `</receiver>`
`</application>`<br>

What is Content Provider?<br>

Android OS Marshmellow and Naughat Changes?
Activity And Fragment LifeCycle?
Service vs AsyncTask?
How to avoid memory leak?
Security Practices in android?

