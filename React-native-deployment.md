First, we need to understand what goes into a React Native app. There are two things:

1. The native code
2. The JavaScript code
![React native](https://cdn-images-1.medium.com/max/800/1*PwmQ0UJo-rPgzBc3XC2e9A.png)

* Over-the-Air (OTA)
An OTA update does pretty much what it says. You send an update out, the user downloads it, and the app updates — much like the web. 
* App Store
If you don’t want to send an update OTA or you’ve made a change that requires it (more on that later), you can update via the app store. 

## Tools
OTA Updates = CodePush
Native Updates = Fastlane
Continuous Integration = Bitrise/CircleCI