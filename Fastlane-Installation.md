### Fastlane Installation

You may refer to official documentation for the latest installation methods:
- https://docs.fastlane.tools/getting-started/ios/setup/


#### Pre-requisite   
You need to meet the following prerequisite to install fastlane
- **macOS & linux** (Currently only support macOS and linux)
- **Xcode Command line tool**  
  - Enter `xcode-select --install` in terminal (1*)
- **Ruby 2.0 or newer**
  - You can check the ruby version:
  - Enter `ruby -v` in terminal
- **Paid Apple Developer Account** with the correct permission  

#### 3 ways to install 
There are 3 ways to install, homebrew is the most recommended way
1. homebrew
    - `brew cask install fastlane`
2. rubygems 
    - `sudo gem install fastlane -NV`
3. installer script
    - Please refer to official document for latest [version](https://docs.fastlane.tools/getting-started/ios/setup/) 

#### Checking fastlane version
You may check the fastlane version to ensure it is installed properly
- Enter `fastlane -v` in terminal

##### Troubleshoot
  1. If Xcode CLT are already installed, you will get this error: command line tools are already installed, use "Software Update" to install updates. If not, it will install Xcode CLT for you.


#### Next Steps  
  - [Fastlane Setup](https://github.com/mikexd91/fastlane-ios/wiki/Fastlane-setup)  
    

