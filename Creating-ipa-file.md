### 6. Compiling and creating IPA file
  - Fastlane takes care of building your app using a feature called gym
  - gym is one of the fastlane toolchain, you can know more about it [here](https://github.com/fastlane/fastlane/tree/master/gym)
  - Open fastfile and add the following lane code ( similar to above ) 

  ```
     desc "Create ipa"
     lane :build do
       increment_build_number
       gym
     end

  ```

  - *This creates a lane called build which uses increment_build_number to increase the build number by 1 (so each build number is unique per iTunes Connect’s upload requirement) and gym to create a signed ipa file.*
  - Save Fastfile, 
  - Nagivate into YOUR PROJECT directory: `cd YOUR_PROJECT/`
  - Enter `fastlane build` in terminal
  - This calls the build lane you added above that starts the build process. 
  - Once it successfully completes, open YOUR PROJECT folder. If everything works, you should have a signed [ProductName].ipa file in the current directory. 

#### Note:
 - You can find out more options for `gym` command by using `fastlane action gym`
 - Upon first build you might encounter this error:
   `There does not seem to be a CURRENT_PROJECT_VERSION key set for this project.  Add this key to your target's expert build settings.`
 - make sure you set the value of this key to 1 in the build settings of your Xcode

#### Next Steps    
 - [Delivery to iTunes Connect] (7. Delivery-to-iTunes-connect)


#### Next Steps  
  - [Delivery to iTunes Connect](https://github.com/mikexd91/fastlane-ios/wiki/Delivery-to-iTunes-connect)

    

