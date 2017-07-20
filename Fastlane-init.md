### 3. Fastlane initialization
   - You may refer to the official documentation [here](https://docs.fastlane.tools/getting-started/ios/setup/ )
   - After installing fastlane, navigate your terminal to your project's directory 
   - Enter `cd project_folder/` in terminal
   - Enter `fastlane init` in your project directory
   - Next, you will be prompted to enter your Apple ID to kickstart the process.
   - *Fastlane uses deliver to sign you into both iTunes Connect and the Apple Developer Portal, and it also verifies an app exists in your account with a matching app identifier. Since this is a new app, it won’t exist, and it will need to be created.*
   - You should see the following output:
   - Enter 'y' to confirm
   - ![screenshot](/uploads/7dd2f9dbce6f3090e19d12acb32672d1/screenshot.png)
   - After some time, you will be prompted:  
     `Created new file './fastlane/Fastfile'. Edit it to manage your own deployment lanes.`
   - Now, Open the your project folder. You will notice that your project now has a fastlane folder with the relevant files:   
      - Appfile, which stores the app identifier and your Apple ID.   
      - Fastfile, which manages the lanes you create to call certain actions.  
        *We will be going through fastfile configuration in the next step*   

#### Troubleshoot:
1. Before setting up, make sure your developer account is properly setup with the right permission to upload onto itunes connect
2. If you get a “permission denied” error while running command, you will need to prefix this command with sudo.
3. If you are prompted `Could not find app with app identifier`, enter the app identifier (bundle id) which can be found in xcode settings
4. If you are prompted `It looks like that **** has already been taken by someone else, please enter an alternative App Name:` - please Type in a unique app name

#### Next Steps  
  - [Fastfile configuration and provision signing](https://github.com/mikexd91/fastlane-ios/wiki/Fastfile-configuration-and-provision-signing)  
 
 
    

