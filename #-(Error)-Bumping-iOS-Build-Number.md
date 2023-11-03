# Bumping iOS Build Number

#### 🤔 What Happened

If you're submitting your iOS app to App Store using the `eas submit` command, you may encounter the error saying you've already submitted a particular version of the app.

#### 💡 Solution

** is important to know that if your project contains an android or ios folder this will be used as the reference point****

1. - **If you are building a managed Expo app**

     Increment the value for the `app version` key in `app.json`. Remember that this value must be a string. Optionally, commit this change. Then, build a new app archive with `eas build`. Wait for the build to finish.

or

     Increment the value for the `expo.ios.buildNumber` key in `app.json`. Remember that this value must be a string. Optionally, commit this change. Then, build a new app archive with `eas build`. Wait for the build to finish.

   ![image](https://github.com/MICU-ADMIN/probono/assets/145974295/ccb926a9-ed30-4e5a-b3de-250975bf44e4)

   - **If you are building a bare React Native app**

     In Xcode, enter your project settings (left click on project name) and increase the _Build_ value under _General -> Identity_ section.

     [<img src="./assets/bumping-ios-build-number/01b-bumping-in-xcode.png" width="800" />](./assets/bumping-ios-build-number/01b-bumping-in-xcode.png)

2. Run `eas submit --platform ios` to upload your app to App Store. Wait for the submission to complete.

![image](https://github.com/MICU-ADMIN/probono/assets/145974295/6e116743-2179-4da2-91b8-269014ef88a3)

3. Wait for Apple to process your build. This may take about 5-10 minutes, depending on how busy Apple servers are. Then you can verify that the app has been submitted by visiting [App Store Connect](https://appstoreconnect.apple.com/apps).

![image](https://github.com/MICU-ADMIN/probono/assets/145974295/c5047c17-b07f-45b6-adb2-1962c952c9ea)
![image](https://github.com/MICU-ADMIN/probono/assets/145974295/5874abce-dee0-496a-9b46-22d037e3d9d7)