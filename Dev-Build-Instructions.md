## Dependencies Required
1. npm 
2. expo
3. For android dev build we need Java as well installed. You can check if you do by `java --version`
> For Windows download here: https://adoptium.net/temurin/releases. For Mac you can use Homebrew to install.
> Make sure to set the JAVA_HOME env var to the path that you installed it to.

## After git cloning a fresh build:
1. `npm install`
2. `npx expo prebuild` This will generate the ios and android folders which are required for dev builds. 
3. Create .env file in project root and put the keys (in Discord).

## Android Emulator:
1. Download Android Studio along with a phone emulator .
2. Open android studio, find the SDK manager, copy the Android SDK path name.
3. In the /android directory (this should appear after prebuild), make a file called 'local.properties' and put `sdk.dir=pathname` (the path you just copied instead of pathname). 
> You might need to change the '/' to '//' on the sdk path if you get an error when building.
4. Open desired emulator in Android Studio. I like to wipe the data every time I redownload a build.
5. `npx expo run:android` to start downloading and bundling the app to the emulator.

## IOS Simulator
1. Make sure Xcode is installed with an up to date IOS version.
2. `npx expo run:ios`

## Notes

If all goes well the app should run, if not, look up your errors and you can find a way around it. If you get stuck ask in the Discord.

After using `npx expo run` the first time, you can use `npx expo start` then press `s` to switch to a dev build, then the letter for desired platform.


