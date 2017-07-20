#### 2. Fastfile configuration and provision signing
   - Open fastfile in a text editor of your choice, disable smart quotes if your editor supports them
   - The following code will explain the syntax of this fastfile

    ```
     # Provides a description for the lane. A lane is a workflow of sequential tasks.
     desc "Creating a code signing certificate and provisioning profile"
     # Names this lane provision.
     lane :provision do
       # Uses produce to create a base app in both iTunes Connect and the Developer Portal with the specified identifier, name, language and version number.
       produce(
          username: 'YOUR_APPLE_ID',
          app_identifier: 'YOUR_UNIQUE_APP_IDENTIFIER',
          app_name: 'YOUR_UNIQUE_APP_NAME',
          language: 'English',
          app_version: '1.0',
          sku: '123abcd'
       )
       # Uses cert to create a new private key and signing request, download and install the generated certificate and import all generated files in your keychain.
       cert
       # Uses sigh to generate a provisioning profile. By specifying force: true, a new provisioning profile is created on each run; this ensures you’re always using the correct code signing certificate.
       sigh(force: true)
     end

    ```
  
   - Each lane is customisable and you can call the lane in terminal by:
     `fastlane provision`
   - Now go ahead and copy the code to your fastfile, change all the necessary information and run the command
   - After successfully executing, you should see your terminal window output the "fastlane summary"
   - ![screenshot2](/uploads/393dbad1051d25fe6bd34202a63e0f7e/screenshot2.png)
   - Log in to iTunes Connect, and your app has already been created.

#### Next Steps  
  - [Taking Snapshots](https://github.com/mikexd91/fastlane-ios/wiki/Taking-snapshots)  

 
    

