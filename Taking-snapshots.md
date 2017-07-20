### 3. Snapshot initialization
   
#### Motivations
 - Manually taking screenshots takes too much time, which also decreases the quality of the screenshots. Since it is not automated, the screenshots will show slightly different content on the various devices and languages. Many companies choose to create screenshots in one language and use them for all languages. 
 - biggest disadvantage of this method is what happens when you need to repeat the process. If you notice a spelling mistake in the screenshots, if you release an update with a new design, or if you just want to show more up to date content, you'll have to create new screenshots for all languages and devices... manually
 
#### Automated screenshot taking
snapshot works with fastlane to automate the process of capturing screenshots of your app. It allows you to:
- Capture hundreds of screenshots in multiple languages on all simulators
- Configure it once, and store the configuration so anyone on the team can run it
- Generate a beautiful web page showing all screenshots on all devices. This is perfect to send to Q&A, marketing, or translators for verification
- Avoid having loading indicators in your App Store screenshots by intelligently waiting for network requests to be finished
- Get a summary of how your app looks like across all supported devices and languages

Snapshot is one of the fastlane toolchain, you can know more about it [here](https://github.com/fastlane/fastlane/tree/master/snapshot)

#### Set up snapshot
   - Navigate to your project folder `cd YOUR_PROJECT/`
   - Enter `fastlane snapshot init` to initialise snapshot files
   - *A Snapfile file will now appear in your fastlane folder. Snapfile lets you specify the devices and languages you want to provide screenshots for.*
   - Open Snapfile and replace the contents of the file with the following code:

   ```
     # A list of devices you want to take the screenshots from
     devices([
       "iPhone 5",
       "iPhone 6",
       "iPhone 6 Plus"
     ])
 
     # A list of supported languages
     languages([
       'en-US',
       'fr-FR'
      ])
 
      # Where should the resulting screenshots be stored?
      output_directory "./fastlane/screenshots"
 
      # Clears previous screenshots
      clear_previous_screenshots true
 
      # Latest version of iOS
      ios_version '10.1'

  ```

  - *This simply sets the devices you want to support, the languages the app supports and specifies the location of the current screenshots directory. clear_previous_screenshots will clear any previously taken screenshots.*
  - Go ahead and uncomment the part on your own snapfile to suit your needs
  - Save the file and close it.
  - Return to your terminal and note the instructions that appeared after running fastlane snapshot init:
![screenshot1](/uploads/6ce7628297cbdca725fce864d73cd1f7/screenshot1.png)
  - Again open `YOUR PROJECT.xcodeproj` in Xcode, then navigate to `File\New\Target`, within the iOS tab’s Test section, select `iOS UI Testing Bundle` then hit Next\Finish.
  - Return to your `YOUR PROJECT folder`’s fastlane directory then drag `SnapshotHelper.swift` into the newly created `YOURPEOJECT_UITests` folder in Xcode.

#### Writing UI Test
  - You need to write the UI test for navigating within your application 
  - you may refer to links below for more resources on UI Test in iOS
  - you may remove both the setUp and tearDown methods, and write your code within testExample:
  - The following code is just an example

  ```
  // 1 
  let app = XCUIApplication()
  setupSnapshot(app)
  app.launch()

  // 2 
  app.buttons["hello"].tap()
  // 3 
  snapshot("01Hello")
    
  // 4 
  app.buttons["bye"].tap()
  snapshot("02Bye")   

   ```

 - ` 1-Set up your test to take snapshots and launch the app. `
 - `2.Automate tapping the Hello button.`
 - `3.Take a snapshot at this point in order to produce a screenshot.`
 - `4.Automate tapping the Bye button, then take another screenshot.`

 - save and close Xcode

#### 4. Taking Snapshots/screenshots
  - Open fastfile and adde the following lane code ( similar to above ) 

  ```
     desc "Take screenshots"
     lane :screenshot do
        snapshot
     end

  ```

  - *Here you’re creating a new lane called screenshot that uses snapshot to take screenshots as specified by the Snapfile, which you just edited.*
  - Save the file, return to Terminal and enter:
    `fastlane screenshot`
  - *Now the screenshots will be captured in the background, it will compile each of the simulators you specified in the snapfile and run UITest that you wrote on each simulator and take the screenshots*
  - *After the process finishes, the html file screenshots.html should automatically open upon screenshot completion and you can scroll through all the screenshots fastlane has taken.*

### Note:
- screenshots on iTunes Connect are categorized by display size, not device; and since the iPhone 6 & 7 both have 4.7 inch displays, and the iPhone 6 Plus & 7 Plus both have 5.5 inch displays, including both the 6’s and 7’s in our screenshots folder would produce duplicate screenshots in iTunes Connect.Therefore there isnt iphone 7 and iphone 7Plus on that list
- change the output directory to `output_directory "./fastlane/screenshots"` as fastlane is unable to find the original path in the template
- iOS UI Test Resources:
  - [WWDC 2015 Introduction to UI Tests ](https://developer.apple.com/videos/play/wwdc2015-406/)
  - [A first look into UI Tests](http://www.mokacoding.com/blog/xcode-7-ui-testing/)
  - [UI Testing in Xcode](http://masilotti.com/ui-testing-xcode-7/)
  - [Automating App Store screenshots using fastlane snapshot and frameit](https://tisunov.github.io/2015/11/06/automating-app-store-screenshots-generation-with-fastlane-snapshot-and-sketch.html)

#### Next Steps  
  - [Creating IPA file](https://github.com/mikexd91/fastlane-ios/wiki/Creating-ipa-file)  
 
    

