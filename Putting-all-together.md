#### 8. Putting it all together
 - Previously we have completed the various stages of the app release process, namely:
    - `fastlane provision`
    - `fastlane screenshot`
    - `fastlane build`
    - `fastlane upload`
 - Now we need to run it one after another, it is still not fully automated
 - To solve this, we can combine the various steps into a new lane
 - Open fastfile and add the following code after the end of upload lane:
 
 ```
   desc "Provision, take screenshots, build and upload to App Store"
   lane :release do
     provision
     screenshot
     build
     upload
   end
 ```

  - Note: you may want to rename this lane as the template will already have a release lane
  - Now you only need to run one command for the entire release process to execute
  - Enter `fastlane release` in terminal
  - Now you have a complete automated app delivery system!


#### Previous Steps 
  - [Fastlane Init](https://github.com/mikexd91/fastlane-ios/wiki/Fastlane-init)
  - [Fastfile configuration and provision signing](https://github.com/mikexd91/fastlane-ios/wiki/Fastfile-configuration-and-provision-signing)  
  - [Taking Snapshots](https://github.com/mikexd91/fastlane-ios/wiki/Taking-snapshots)  
  - [Creating IPA file](https://github.com/mikexd91/fastlane-ios/wiki/Creating-ipa-file)  
  - [Delivery to iTunes Connect](https://github.com/mikexd91/fastlane-ios/wiki/Delivery-to-iTunes-connect)
  - [Submit for review](https://github.com/mikexd91/fastlane-ios/wiki/Submit-for-review)
  - [Putting all together](https://github.com/mikexd91/fastlane-ios/wiki/Putting-all-together)  
 
    

