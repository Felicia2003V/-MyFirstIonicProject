[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/0lauYHJf)
[![Open in Codespaces](https://classroom.github.com/assets/launch-codespace-2972f46106e565e64193e422d61a12cf1da4916b45550586e14ef0a7c637dd04.svg)](https://classroom.github.com/open-in-codespaces?assignment_repo_id=22914908)
# MyFirstIonicProject

This project will be generated with [Ionic CLI](https://ionicframework.com/docs/cli).

## Steps

### Setup your machine for Ionic development
> [!NOTE]
> **These steps are not needed on a lab PC - you ONLY need them on your own machine/laptop**  
> **Skip to [Create your Ionic project](#create_project) if you are on a lab PC**

Install the following packages with default options, except as noted.
1. Install Visual Studio Code from https://code.visualstudio.com/download - download the **System Installer** version for **Windows** or if you use a different OS the version for that OS
2. Install Git from https://git-scm.com/downloads
   2.1. Install with default options *EXCEPT* On the **Choosing the default editor used by Git** page select **Use Visual Studio Code as Git's default editor**
   2.2. After installation launch a shell and issue the following commands to set the details of your username and email
 ```shell
 git config --global user.name "FIRST_NAME LAST_NAME"
 git config --global user.email "MY_NAME@example.com"
 ```  
3. You should also install a GUI client for Git from https://git-scm.com/downloads/guis  
   3.1. GitHub Desktop https://desktop.github.com/  
   3.2. Git extensions https://gitextensions.github.io/  
   3.3. TortoiseGit https://tortoisegit.org/
4. Install the LTS version of Node from https://nodejs.org
5. Upgrade NPM  
 - On Windows start a CMD (Command Prompt) with Run as Administrator  
 ```shell
 powershell Set-ExecutionPolicy Unrestricted -Scope CurrentUser –Force
 npm install --global --omit=dev npm-windows-upgrade
 npm-windows-upgrade --npm-version latest
 ```  
 - On *nix (macOS, Linux)
 ```shell
 sudo npm install -g npm@latest
 ```
6. Install the Ionic CLI (together with other useful packages) globally
 - On Windows start a CMD (Command Prompt) with Run as Administrator (you can reuse the one you already have)
 ```shell
 npm install -g @ionic/cli capacitor-resources native-run cordova-res
 ```
 - On *nix (macOS, Linux)
 ```shell
 sudo npm install -g @ionic/cli capacitor-resources native-run cordova-res
 ```
7. Install Android Studio (if you don't already have it)
Android Studio is Google's IDE for creating native Android applications. You can install Android Studio by going to the [Android Studio download page](https://developer.android.com/studio).

Once Android Studio has been installed, you need to install an Android SDK package.

Developing Android apps requires some Android SDK packages to be installed. Make sure to install the Android SDK Tools, and a version of the Android SDK Platforms for API 22 or greater.

In Android Studio, open **Tools -> SDK Manager** from the menu and install the platform versions you'd like to test with in the SDK Platforms tab. To get started, you only need to install one API version.

8. For generating iOS applications
> [!WARNING]
> To build iOS apps, you will need **macOS**.

In order to develop iOS applications using Capacitor, you will need four additional dependencies:
- Xcode
- Xcode Command Line Tools
- Homebrew
- CocoaPods

#### Xcode
Xcode is Apple's IDE for creating native macOS, iOS, and iPadOS applications. You can install Xcode by [using the Apple App Store](https://apps.apple.com/us/app/xcode/id497799835?mt=12) on your Mac. Capacitor 5 requires a minimum of Xcode 14.1.

#### Xcode Command Line Tools
The Xcode command line tools are additional tools not included with the core of Xcode that are required for building and testing your application. Once Xcode has been installed, you can install the Xcode Command Line Tools by running the following command in your terminal:
```shell
xcode-select --install
```
After inputting your password and waiting for a few minutes for the packages to install, you can verify that the tools are installed by running the following command:
```shell
xcode-select -p
```
#### Homebrew
Homebrew is a package manager for macOS package. You need to install it in order to install CocoaPods for both Intel and Apple Silicon Macs.

To install Homebrew, run the following bash command:
```shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
#### CocoaPods
CocoaPods is an iOS dependency manager that Capacitor uses to install and manage native dependencies for your iOS project. You can install CocoaPods by running the following command in your terminal:
```shell
brew install cocoapods
```
You can verify that CocoaPods has installed correctly by running the following command:
```shell
pod --version
```

### <a name="create_project">Create your Ionic project</a>
Open a shell prompt (CMD on Windows / shell on *nix - macOS, Linux) and navigate to a directory where you have rights to create directories.  
Here you can create your project by issuing the following command:
```shell
ionic start MyFirstIonicProject blank --type=angular --capacitor
```
This will create an Ionic Framework project based on the **blank** template using **Angular** amd also **Capacitor**

You should choose **NgModules** at the following prompt:
```shell
? Would you like to build your app with NgModules or Standalone Components?
 Standalone components are a new way to build with Angular that simplifies the way you build your app.
 To learn more, visit the Angular docs:
 https://angular.io/guide/standalone-components

 (Use arrow keys)
> NgModules
  Standalone
```

Wait until the initial project is configured and the necessary packages are downloaded and installed in the project.  
If you are asked to create an Ionic account, you can just press ENTER  
```shell
? Create free Ionic account? (y/N)
```

Change the current directory to your project directory.
```shell
cd MyFirstIonicProject
```
#### Prepare your project to checkout the github assignment on top of the newly created project
Remove the .git directory so that you could checkout the assignment from github and be able to track your project on github
- On Windows if using CMD (Command Prompt)
```shell
rmdir /Q /S .git
```
- On Windows if using PowerShell
```shell
rm -recurse -force .git
```
- On *nix (macOS, Linux)
```shell
rm -rf .git
```
#### Checkout the github assignment on top of the newly created project
Following commands need to be executed in the shell from the project directory. After the last command you will have the **LICENSE** and **README.md** file from the assignment, togehter with some starter project files that will owerrwrite the existing files.
> Initialize the local repo
```shell
git init
```
> Set the online repo
```shell
git remote add origin <your-git-repo-URL>
```
> Get the data from the online repo
```shell
git fetch
```
> Reset the local repo so that it will allow existing files
```shell
git reset --mixed origin/main
```
> Rename the "master" branch to "main" as this is the name we are using on github.
```shell
git branch -m main
```
> Setup the local "main" branch to track "origin/main" from the github repo
```shell
git branch --set-upstream-to=origin/main main
```
> Checkout the files from the github repo and owerwrite any local files with the same name as in the online repo
```shell
git checkout -- .
```
#### Add all the files from the newly created project and commit to the github repository's main branch
Following commands need to be executed in the shell from the project directory.
> Add all the local files that are not tracked to the repo
```shell
git add --all
```
> Commit all the changes
```shell
git commit -m "My first commit"
```
> Upload the changes to the online repo
```shell
git push origin main
```
> [!IMPORTANT]
> **DON'T FORGET** Whenever you consider you have completed a part of your project, or at the end of a lab you should add your modifications, commit them and push them to the repository, by issuing the following commands:
```shell
git add --all
git commit -m "Explaining my changes"
git push
```

#### Continue to work on your project
> [!NOTE]
> Now your project is linked to your assignment and any modifications can be tracked and versioned

In this simple project we will explore the basics of Ionic, covering the following concepts:
- Creating a starter project
- Using inputs
- Doing a simple processing
- Displaying a result
- Running the application in a browser
- Debugging the application using a browser
- Adding a platform to the application (Android)
- Generating the deployable package for the platform (for Android is an APK)
- Deploying the application on a physical/virtual device
- Testing the application on a physical/virtual device

### You should use an IDE like Visual Studio Code
From the project directory start **Visual Studio Code**

```shell
code .
```
If you did not configured yet Visual Studio Code with essential plugins please do so by installing the following list of plugins:
- Angular Essentials (John Papa)
  - Angular Language Service (Angular)
  - Angular Snippets (John Papa)
  - ESLint (Microsoft)
  - Prettier - Code formatter (Prettier)
  - Material Icon Theme (Philipp Kief)
  - GitHub Copilot (GitHub)
  - Peacock (John Papa)
- Ionic (Ionic)
- Todo Tree (Gruntfuggly)
- Version Lens (pflannery)
- One Dark Pro / One Dark Pro ++ (TPack) - a good theme
- vscode-icons (VSCode Icons Team)
- FiraCode font (SeyyedKhandon)
- Android WebView Debugging (Michael Potthoff)

Recommended settings:
File => Preferences => Settings
```json
{
  "editor.fontFamily": "Fira Code",
  "editor.fontLigatures": true,
  "typescript.referencesCodeLens.enabled": true,
  "typescript.implementationsCodeLens.enabled": true,
  "telemetry.telemetryLevel": "off"
}
```
From the menu start a **Terminal** to be able to issue commands directly from the IDE.

### Start your project in a browser
From the terminal you opened give the following command:
```shell
ionic serve
```
This will compile your project and launch a local web server that is publishing your app and also will launch a browser that will open your application.

### Clean your project
First let's replace the content of `src/app/home/home.page.html` file with the following:
```html
<ion-header>
  <ion-toolbar>
    <ion-title>
      My First Ionic Project
    </ion-title>
  </ion-toolbar>
</ion-header>

<ion-content>
</ion-content>
```

### Explore the available Ionic components
You can explore the available Ionic components here: https://ionicframework.com/docs/components

### Create the UI of our calculator app
Edit the `src/app/home/home.page.html` file and:
- Add 2 items with inputs to accept the 2 numbers to be added together. Set the correct type for the inputs to accept only numbers.
   - Make the labels stacked (you can experiment with different positions)
   - Specify the type as number
   - Specify a placeholder "0"
   - Set the input to clear the value when starting a new edit
   - Use BiDirectional databinding (the banana notation)
- Add another item with a label that will show the result. It can also be a readonly input.
   - You should make the input readonly
   - Make the label stacked
   - Specify a placeholder "0"
   - Use simple databinding
- Add a button that when pressed will call a function to process the data and set the result
   - Make the button to expand the full width of the screen
   - Specify a function that will handle the click event

Edit the `src/app/home/home.page.ts` file and:
- Declare 3 member variables:
   - result, number1, number2 - all of type number and initialize them to 0
- Declare the function you specified on the button to handle the click event
   - Assign to the result the sum of number1 and number2

Test the application.

### Debugging
**Allways save all the modified files!!!**

There are multiple ways to debug your Ionic application.  
The simplest one is using a browser. For this you can press `Ctrl+Shift+P` and search for `Debug: Open Link`, then specify the URL of your application (this is usually http://localhost:8100), but check the output of `ionic serve`

#### Place a breakpoint
Open the `src/app/home/home.page.ts` file and place a breakpoint on the line where you perform the sum of the two numbers.  
Go back to the browser, fill in the values of the two numbers and press the button to calculate the sum. At this point the processing should stop in VSCode at the line with the breakpoint.  
You can evaluate the value of the variables, debug step by step and perform other debug operations - you can also modify the values of the variables if you want.

### Adding a platform to the application (Android)
You can interrupt the running server by pressing `Ctrl+C` or you can open an other **Terminal** to issue the commands necessary to add a new platform to your application.  

Before adding a platform you **MUST** perform a build of your application by issuing the following command:
```shell
ionic build
```

You can add several platforms:
- Android
- iOS
- @capacitor-community/electron - this can run your application on a desktop PC (Windows, Linux, Mac)

Also you can deploy the result of the build process, which is in the **www** directory to a web server and access your application through a browser from that web server.

So let's add the Android platform:
```shell
ionic capacitor add android
# This should be done the first time
ionic capacitor copy android
# This should be done every time you change something and want to regenerate the android APK
ionic capacitor sync android
# Open the Android project in Android Studio and do the build and package
ionic capacitor open android
```

#### Run your application on a physical/virtual device
From Android Studio after the project opens you can choose to run your application on a physically connected device or on a virtual device.

From the `Run` menu choose `Run 'app'`.

#### Build an APK
Using Android Studio you can build a Debug APK or a Signed Release APK that can be published on Google Play.

From the `Build` menu choose `Build Bundles / APK(s)` => `Build APK(s)`. After the build finishes there will be a popup window with a link to `locate` the generated APK.

The Debug APK file `app-debug.apk` is found in the `android\app\build\outputs\apk\debug` directory. You can transfer this to your device install it and run and test your application.

From the same `Build` menu you can choose `Generate Signed Bundle / APK` to prepare your application to be published on Google Play or to distribute/install it yourself.

#### Adding the Electron platform
> [!NOTE]
> **At the moment @capacitor-community/electron is not compatible with NODE 22**

For this you need to install the `@capacitor-community/electron` package first.
```shell
npm i @capacitor-community/electron
```
Then you can add this platform:
```shell
ionic build
ionic capacitor add @capacitor-community/electron
# This should be done the first time
ionic capacitor copy @capacitor-community/electron
# This should be done every time you change something and want to update the electron package of your application
ionic capacitor copy @capacitor-community/electron
# Open the electron application
ionic capacitor open @capacitor-community/electron
```

For more details on how to build the desktop app consult: https://capacitor-community.github.io/electron/

##### For @capacitor-community/electron there are some fixes that needs to be applied
```shell
cd electron
npx npm-check-updates -u
npm i
```
See:
- https://github.com/electron-userland/electron-builder/issues/7837
- https://github.com/vitejs/vite/issues/15714
- https://github.com/iqrf/iqrf-gateway-webapp/commit/6ce72d09feeafe6986e2f0be5851bc6d4a102aad
