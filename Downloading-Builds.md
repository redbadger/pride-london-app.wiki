It is possible to build the Pride in London app locally if you so desire - just open the Android Studio/Xcode project for your desired branch and go through the build process. 
However, if you wish to skip this process you can just download a build from Hockeyapp or Fabric. 

# Alpha or Beta build? 
### Alpha
Whenever a commit is made to a branch in GitHub, a new alpha build is kicked off. It will use the branch that was committed to, which means it won’t include code from other branches which are yet to be merged to master.

Make sure to check the version release notes to see if the Alpha contains the branch you are looking to test. 

### Beta
Once a pull request is merged to the master branch in GitHub, a new beta build is kicked off. It will include everything that has already been committed to master at that point. 

# HockeyApp
HockeyApp is useful if you want to quickly test the latest alpha/beta versions of the app. 

The first step to using HockeyApp is to get yourself an invite. Post in the Pride Slack channel and someone will invite you. Then you can download the HockeyApp app for your device:
* Go to www.hockeyapp.net on your device and log in. 
* Navigate to the “Devices” page. 
* Under “Current Device” select ‘Install HockeyApp’.
* Download and install HockeyApp. 
* Open the app and sign in.

Now you can access alpha / beta builds. Android allows you to install previous versions of both - unfortunately, iOS only allows you to install the latest version. Additionally, before you can install an iOS build the UDID for the device will need to be accepted by a HockeyApp admin.

# Fabric (Crashlytics)
Fabric (more specifically Crashlytics) allows you to download previous versions of the app for both Android and iOS. 

Once again, the first step is to get an invite to Fabric. Post in the Pride Slack channel and someone will invite you. 

You don’t need to install the Fabric app unless you wish to view event data on your device. 

To install build versions you need to be ‘invited’ to test that version. You can do this yourself by doing the following:
* Login to www.fabric.io
* Choose the app version you want from the “Select App” button (at the top of the left toolbar, to the right of the dashboard button)
* Select “Beta” (under the “Tools” section in the toolbar)
* Choose the Build version at the top of the page
* Click “Add Testers” and find your name/email in the list (or enter an email if not already included)
* Click the mail icon next to your name

You will then be sent an email inviting you to test that version of the app. Open the email on your device. It will ask you to download and install the “Beta by Crashlytics” app - do this, then continue into the app (confirming your username along the way).

Now you can test the versions of the app you have an invite for! Open the Alpha/Beta app from the dashboard and you should see a Download button. Below the Release Notes it should show “Previous Versions” - again it will only include versions you have been invited to test. 

If you wish to automatically receive an invite for every build, you can join the “Badgers” group in Fabric - if you are unable to join yourself, post in the Pride channel and a Fabric admin can add you.

# Downloading a build for upload to BrowserStack
If you need a build to upload to BrowserStack,  it is possible to download the .apk/.ipa installers directly from the HockeyApp website (open the desired app from the Dashboard and click “Download”). Unfortunately downloads from the HockeyApp website are limited to the latest version of Alpha/Beta builds. 

Currently, the simplest way to acquire the desired build is to use CircleCI (post in the Pride slack channel if you need access). 

If the branch Pull Request is still open:

* On the PR page, open the checks section (at the bottom)
* Click on the Details for alpha-android/alpha-ios
* Open the Artefacts tab, then click on the dropdowns that appear until you see the .apk/.ipa. Click on it to download. 
  * Android:
    * Container/home/circleci/project/android/app/build/outputs/apk/alpha/release/
  * iOS:
    * Container/distiller/project/output/gym/

If the branch Pull Request has been merged already:

* Make sure you are viewing All branches/All builds on CircleCI
* Look through the list of successful builds for the latest one that contains the branch you wish to test 
  * There will be multiple builds for each commit, you are looking for the ones labeled “alpha-android” or “alpha-ios” (this is found in the column to the right of the commit information)
* Find the installer in the Artefacts tab (see above)

