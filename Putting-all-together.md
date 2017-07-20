8. Putting it all together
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
  - Running the terminal command
  - `fastlane release`

#### Previous Steps 
  - [Fastlane Init](https://github.com/mikexd91/fastlane-ios/wiki/Fastlane-init)
  - [Fastfile configuration and provision signing](https://github.com/mikexd91/fastlane-ios/wiki/Fastfile-configuration-and-provision-signing)  
  - [Taking Snapshots](https://github.com/mikexd91/fastlane-ios/wiki/Taking-snapshots)  
  - [Creating IPA file](https://github.com/mikexd91/fastlane-ios/wiki/Creating-ipa-file)  
  - [Delivery to iTunes Connect](https://github.com/mikexd91/fastlane-ios/wiki/Delivery-to-iTunes-connect)
  - [Submit for review](https://github.com/mikexd91/fastlane-ios/wiki/Submit-for-review)
  - [Putting all together](https://github.com/mikexd91/fastlane-ios/wiki/Putting-all-together)  
 
    

