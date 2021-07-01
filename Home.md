Open Workout Tracker is an iPhone app and corresponding Apple Watch companion that allows you to track numerous exercises, from running and cycling to strength training.

The software is designed with the belief that the data generated from the app belongs to the user. Furthermore, nothing should be transmitted off the device without the user's express consent. This means you can use this software without being tracked, without needing to sign up for any services, and without being presented with any form of advertising.

<p align="center">
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/main_screen.png?raw=true" alt="Main Screen" width=256/>
</p>

# Editing the User Profile

One of the first things you'll want to do before using the app is to edit the user profile. The data you provide here is used to refine the calorie calculations.

If you give the app access to [Health Kit](https://www.apple.com/ios/whats-new/health) then it can read your existing birthdate, height, and weight information so that you do not have to enter it manually. Also, when paired with Apple Health Kit, your weight will be read each time the application starts so that this information is always up-to-date.

# Pairing Bluetooth Sensors

Bluetooth low energy devices (sometimes branded as Bluetooth SMART devices) are supported. You can use these devices to add heart-rate monitoring to your workouts or to log power, cadence, and wheel speed data when using a bicycle.

As Bluetooth low energy devices are not backwards compatible with earlier versions of the Bluetooth specification, you will need to have a phone which implements v4 or greater of the Bluetooth specification. The iPhone began supporting this specification with the introduction of the iPhone 4S in 2011.

To pair with a sensor, first activate the sensor while in the proximity of your phone. Next, select **Edit** from the app's main screen and the select **Sensors** from the menu. Make sure **Scan for Bluetooth Sensors** is enabled. Any compatible sensors that are found will be listed on the table. Select any sensors that you wish to pair with. The software will remember these selections.

<p align="center">
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/edit_menu.png?raw=true" alt="Edit Menu" width=256/>
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/sensors.png?raw=true" alt="Sensors Screen" width=256/>
</p>

# Bicycle Mounting

Mount your iPhone on your bicycle in a manner that is secure. It is suggested that you mount it to either the handlebars, the handlebar stem, or aerobar extensions. When cycling and using this app, be sure to follow all applicable laws and always pay attention to the road.

<p align="center">
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/bike_mount.jpg?raw=true" alt="Bike Mount" width=512/>
</p>

Personally, I use the Quad Lock system as it is the most secure mount that I have found. My setup appears in the above photograph.

# Starting a Workout

To start a workout, select **Start Workout** from the main screen. This will present you with a list of exercises to choose from. After you make your selection you will be taken to the screen for that exercise. From here, you can start, stop, and monitor your activity.

<p align="center">
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/select.png?raw=true" alt="Select Workout" width=256/>
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/cycling.png?raw=true" alt="Cycling Screen" width=256/>
</p>

# Exporting Data

Open Workout Tracker respects your privacy and does not automatically export data from your phone. To export data from your device, you will need to follow one of the procedures given below.

### Exporting an Individual Workout

1. Navigate to the workout summary screen and select **Export**, located at the bottom of the screen. You are automatically taken to the summary screen after stopping an activity. You can also get back to this screen by selecting **View** from the main screen, then **History**, followed by the activity you wish to view.
2. Select the data format. The options are:
* [GPX](https://en.wikipedia.org/wiki/GPS_eXchange_Format)
* [TCX](https://en.wikipedia.org/wiki/Training_Center_XML)
* [CSV](https://en.wikipedia.org/wiki/Comma-separated_values)
3. Either save the file to your iCloud Drive or email the file to yourself (or someone else).

Note: GPX files will include the gpxtcx extensions, if external sensor data is present. If you are unsure of which format to choose, select **GPX File**. If the workout you are exporting does not contain any location information then the only option will be a CSV file. This is the case when exporting strength workouts such as pull-ups, push-ups, and squats.

<p align="center">
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/export_workout1.png?raw=true" alt="Export Menu" width=256/>
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/export_workout2.png?raw=true" alt="Export Menu" width=256/>
</p>

## Importing a Workout Into Strava

1. Export a workout from your phone as a GPX or TCX file by emailing it or saving it to your iCloud drive.
2. Save the file to your computer (or locate it in your iCloud drive).
3. Log into your Strava account.
4. Press the **Upload Activity** button in the upper right corner.
5. Select **From File** from the menu on the left-hand side of the screen.
6. Select **Choose Files** and locate the GPX file on your computer.
7. Wait for the file to upload and be processed by Strava.
8. Select **Save and View**.

## Importing a Workout Into Garmin Connect

1. Export a workout from your phone as a GPX or TCX file by emailing it or saving it to your iCloud drive.
2. Save the file to your computer (or locate it in your iCloud drive).
3. Log into your Garmin Connect account.
4. Press the **Upload** button in the upper right corner.
5. Select **Manual Upload**.
6. Select **Choose File**.
7. Select **Upload Activities From File**.

## Exporting Summary Data

1. While on the **History** screen select **Export Summary**, located in the lower-right corner.
2. Select the type of workout you wish to summarize.
3. Email the file to yourself (or someone else). Alternately, you can save it to your iCloud drive and retrieve it from another device that is signed into your iCloud account.

## Things To Do With This Data

GPX and TCX files can be uploaded to numerous workout tracking websites, such as [Strava](http://strava.com) or [Garmin Connect](http://connect.garmin.com). A CSV file will contain raw GPS and accelerometer data and is intended for use with Microsoft Excel. The ability to export raw data as a list of comma-separated values exists for those who wish to build their own analytic tools using the data collected on their phone.

# Viewing Previous Activities

Activities can be analyzed within the app by navigating to the **Summary** screen. You are automatically taken to the summary screen after stopping an activity. You can also get back to this screen by selecting **View** from the main screen, then **History**, followed by the activity you wish to view.

The Summary view displays a map of the activity along with a list of all averages and superlatives, along with graphs for items such as speed, power, cadence, and heart rate (when applicable).

<p align="center">
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/speed.png?raw=true" alt="Speed Graph" width=256/>
</p>

<p align="center">
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/power.png?raw=true" alt="Power Graph" width=256/>
</p>

# Enabling Broadcast

Broadcast is NOT enabled by default. To enable broadcast, select **Edit** from the app's main screen and the select **Settings**. From the **Settings** screen enable **Broadcast To the Internet**. You will be presented with a URL from which your friends can monitor your bike ride, run, or hike.

# Generating Workout Plans

TODO

# Using the Companion Watch App

An Apple Watch application was developed to serve as a companion to the iPhone app. I developed this primarily for running, as I don't like running with my phone.

## Starting an Activity

<p align="center">
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/watch_main.png?raw=true" alt="Watch Main" width=256/>
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/watch_start.png?raw=true" alt="Watch Start" width=256/>
</p>

## Viewing Previous Activities

<p align="center">
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/watch_history.png?raw=true" alt="Watch History" width=256/>
<img src="https://github.com/msimms/OpenWorkoutTracker/blob/master/Docs/Images/watch_history_details.png?raw=true" alt="Watch History Details" width=256/>
</p>

## Syncing Activities With the Phone

Activities are sent to the iPhone app whenever the watch app is opened, assuming the phone is paired and within range.

## Live Tracking Using an LTE-Enabled Watch

TODO
