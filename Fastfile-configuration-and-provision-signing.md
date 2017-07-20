### 4. Fastfile configuration and code signing
   - You may refer to [this](https://docs.fastlane.tools/) for a quick summary of fastfile
   - First, open fastfile in a text editor of your choice
   - The following code will explain the syntax of this fastfile

    ```
     # Provides a description for the lane. 
     desc "Creating a code signing certificate and provisioning profile"
     lane :provision do
       produce(
          username: 'YOUR_APPLE_ID',
          app_identifier: 'YOUR_UNIQUE_APP_IDENTIFIER',
          app_name: 'YOUR_UNIQUE_APP_NAME',
          language: 'English',
          app_version: '1.0',
          sku: '123abcd'
       )
       cert
       sigh(force: true)
     end

    ```
  
#### lane
 - `lane :provision do` ..... `end`
 - A lane is a workflow of sequential tasks. It is like functions that you can customise for your own needs.
 - In this example, this lane is named: provision
 - to execute this lane, simply type `fastlane provision` in terminal

#### produce
 - produce is used to create a base app in both iTunes Connect and the Developer Portal with the specified identifier, name, language and version number.
 - produce is one of the fastlane toolchain, you can know more about it [here](https://github.com/fastlane/fastlane/tree/master/produce)
 - necessary parameters like identifier, name, language and version number have to be provided

#### cert
 - cert is used to create a new private key and signing request, download and install the generated certificate and import all generated files in your keychain.
 - cert is one of the fastlane toolchain, you can know more about it [here](https://github.com/fastlane/fastlane/tree/master/cert)

#### sigh
 - sigh is used to generate a provisioning profile. By specifying force: true, a new provisioning profile is created on each run; this ensures you’re always using the correct code signing certificate.
 - sigh is one of the fastlane toolchain, you can know more about it [here](https://github.com/fastlane/fastlane/tree/master/sigh)

#### Code signing & iTunesConnect app creation
  - Now go ahead and copy the code to your fastfile, change all the necessary information and run the command `fastlane provision`
   - After successfully executing, you should see your terminal window output the "fastlane summary"
   - ![screenshot2](/uploads/393dbad1051d25fe6bd34202a63e0f7e/screenshot2.png)
   - Log in to iTunes Connect, and your app has already been created.
   - You can find out more about code signing [here](https://docs.fastlane.tools/codesigning/getting-started/)

### Note: 
- You can even download ready made fastfile from [here](https://fabric.io/features/distribution?utm_campaign=github_readme)

#### Next Steps  
  - [Taking Snapshots](https://github.com/mikexd91/fastlane-ios/wiki/Taking-snapshots)  

 
    

