7. Submit for review
 - to automatically submit for review after upload to iTunes Connect, simply add a parameter in the deliver lane

    ```
     desc "Upload to App Store"
     lane :upload do
        deliver(submit_for_review: true)
     end

    ```

  - And replace the Deliverfile with some additional information necessary for submission

    ```
     # 1 Set your price tier to 0, indicating it’s a free app.
     price_tier 0
     # 2 Once you fill out the first four lines within app_review_information with the appropriate values, app_review_information provides your contact information to the app review team. Since fastlane doesn’t currently have a boolean-responsive key to indicate that no demo account is needed, you can simply indicate that no demo account is needed within the review notes.
     app_review_information(
        first_name: "YOUR_FIRST_NAME",
        last_name: "YOUR_LAST_NAME",
        phone_number: "YOUR_PHONE_NUMBER",
        email_address: "YOUR_EMAIL_ADDRESS",
        demo_user: "N/A",
        demo_password: "N/A",
        notes: "No demo account needed"
     )
     # 3 The submission information answers the questions you’re typically presented with after selecting the “Submit For Review” button. (You can find other available keys here.)
    submission_information({    
       export_compliance_encryption_updated: false,
       export_compliance_uses_encryption: false,
       content_rights_contains_third_party_content: false,
       add_id_info_uses_idfa: false
    })
    # 4 Setting automatic_release to false allows you to release this version of the app manually after it’s accepted by app review.
    automatic_release false
    # 5 Provide the app icon file location to fastlane.
    app_icon './fastlane/metadata/AppIcon.png'
    # 6 Provide the iTunes Rating Configuration file location to fastlane. You need to manually create this file.
    app_rating_config_path "./fastlane/metadata/itunes_rating_config.json"

    ```

  - Note: itunes_rating_config.json


    ```
    {
  "CARTOON_FANTASY_VIOLENCE": 0,
  "REALISTIC_VIOLENCE": 0,
  "PROLONGED_GRAPHIC_SADISTIC_REALISTIC_VIOLENCE": 0,
  "PROFANITY_CRUDE_HUMOR": 0,
  "MATURE_SUGGESTIVE": 0,
  "HORROR": 0,
  "MEDICAL_TREATMENT_INFO": 0,
  "ALCOHOL_TOBACCO_DRUGS": 0,
  "GAMBLING": 2,
  "SEXUAL_CONTENT_NUDITY": 0,
  "GRAPHIC_SEXUAL_CONTENT_NUDITY": 0,
  "UNRESTRICTED_WEB_ACCESS": 0,
  "GAMBLING_CONTESTS": 0
}
   ```

 - Now you may return to your terminal and run:
   `fastlane upload`


#### Next Steps  
  - [Putting all together](https://github.com/mikexd91/fastlane-ios/wiki/Putting-all-together)  
 
    

