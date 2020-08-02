The following steps will set up a full development environment suitable for running and testing Flamingille.

# Initialization

Start by cloning the repo

```
git clone https://github.com/comp0cker/flamingille
```

Checkout to the alpha branch

```
cd flamingille
git checkout alpha
```

Installing packages...

```
npm i
```

## Back End Initialization

Then, [install the Amplify CLI](https://docs.amplify.aws/cli) if you haven't already, and add Amplify locally

```
amplify pull
```

Enter in the default for all settings. When you get to `Enter your Google Web Client ID for your OAuth flow: `, enter in the Google Web Client ID, then Google Web Client Secret following, provided (if you don't have it, contact Jared).

## iOS Initialization

For iOS, you're also going to need to install the necessary Pods before you start testing:

```
cd ios
pod install
```

# Testing

Now, you should be able to run (in the root directory of the app):

```
react-native run-ios
```

or

```
react-native run-android
```

to spin up the app on either iOS or Android.

Note: you will have to have the appropriate simulator to run the app on your computer. iOS simulators come packaged with Xcode, and Android simulators come packaged with Android Studio.
