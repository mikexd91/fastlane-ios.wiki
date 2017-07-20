#### 5. Compiling and creating IPA file
  - Open fastfile and adde the following lane code ( similar to above ) 

  ```
     desc "Create ipa"
     lane :build do
       increment_build_number
       gym
     end

  ```

  - This creates a lane called build which uses increment_build_number to increase the build number by 1 (so each build number is unique per iTunes Connect’s upload requirement) and gym to create a signed ipa file.
  - Save Fastfile, then inside YOUR PROJECT directory in Terminal, enter the following command:
  - `fastlane build`
  - This calls the build lane you added above that starts the build process. Once it successfully completes, open YOUR PROJECT folder. You should see the signed ipa file


#### Next Steps  
  - [Delivery to iTunes Connect](https://github.com/mikexd91/fastlane-ios/wiki/Delivery-to-iTunes-connect)

    

