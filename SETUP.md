# Build the APK

Needs Flutter (stable) and Android Studio with the Android SDK.

## 1. Create the project
    flutter doctor
    flutter create --platforms=android study_tracker
Copy `lib/` and `pubspec.yaml` from this zip into it (replace existing files),
and delete `test/widget_test.dart`.

## 2. android/app/src/main/AndroidManifest.xml
Above `<application>`:

    <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
    <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM"/>
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
    <uses-permission android:name="android.permission.VIBRATE"/>

Inside `<application>`:

    <receiver android:exported="false"
        android:name="com.dexterous.flutterlocalnotifications.ScheduledNotificationReceiver"/>
    <receiver android:exported="false"
        android:name="com.dexterous.flutterlocalnotifications.ScheduledNotificationBootReceiver">
        <intent-filter>
            <action android:name="android.intent.action.BOOT_COMPLETED"/>
            <action android:name="android.intent.action.MY_PACKAGE_REPLACED"/>
        </intent-filter>
    </receiver>

## 3. android/app/build.gradle.kts (required, or the build fails)
Inside `android { compileOptions { ... } }` add:

    isCoreLibraryDesugaringEnabled = true

At the bottom of the file add:

    dependencies {
        coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.4")
    }

## 4. Build
    flutter pub get
    flutter build apk --release

APK: build/app/outputs/flutter-apk/app-release.apk
Install over USB with `flutter install`, or copy the APK to your phone.

## On the phone
Allow notifications and "Alarms & reminders". If reminders arrive late,
turn off battery optimisation for the app. Open the app at least once every
two weeks, because reminders are scheduled 14 days ahead.
