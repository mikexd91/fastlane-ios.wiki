### 7. Delivery to iTunes Connect
  - Deliver uploads screenshots, metadata and binaries to iTunes Connect. Use deliver to submit your app for App Store review.
  - Deliver is one of the fastlane toolchain, you can know more about it [here](https://github.com/fastlane/fastlane/tree/master/deliver)
  - Navigate into YOUR PROJECT: `cd YOUR PROJECT`
  - Initialize deliver tool: `fastlane deliver init`
  - This will create
     - **Deliverfile**, which lets you add the required metadata when submitting your app to the App Store.
     - **metadata folder**, that contains a bunch of text files there that contain common App Store items like the description, keywords, categories, etc. These files are used to set your app’s metadata information displayed on the App Store. 
  - Some of the metadata information are compulsory for fastlane deliver to function properly, whereas some you can fill in at a later time
  - The compulsory information are:
     - privacy_url.txt
     - support_url.txt
     - copyright.txt (which must include year eg: (c) 2017 Isobar
  - Open fastfile and add the following code after the end of the build lane

       ```
     desc "Upload to App Store"
     lane :upload do
        deliver
     end

    ```

  - Open your Terminal window and enter the following command:
    `fastlane upload`
  - After successful completion of the process, log in to your iTunes Connect account. All screenshots, description and build version 1.0 should be uploaded and ready.


#### Next Steps  
  - [Submit for review](https://github.com/mikexd91/fastlane-ios/wiki/Submit-for-review)
 
 
    

