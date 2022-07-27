### Email
* Review the configuration fields
* Review the goals and scores on events
* Testing the links in the email
* Testing the unsubscribe link
* Checking emails in mobile/tablet/desktop
* Checking emails in Email on Acid 
* Designate “Sign-Off” person for each email to review and confirm before send
* Link to documentation for Email Best Practices checklist and including a GIF in emails


### Direct Mail
* Review the domain name/complete URL/QR code URL
* Review the required fields for Printers (name, mailing address, and Purls…)
* In the automated file uploading process, review the behavioral filter to make sure contacts will be in the lists only once
* Review the FTP folder path/username/password and test it to make sure DM app can connect, and upload a file


### Direct Mail with Automated FTP Export (Daily/Weekly)
* Verify with client the fields that they would like to be sent on each export
* Review the standard and behavioral filters that is feeding contacts down to the DM element, should have a behavioral filter of “Record Succeeded” Equal 0 associated with the element being checked
* Review the FTP folder path with username and password, sftp://username:password@ftp.hostedftp.com/path/
* The username and password are the admin credentials to the FTP 
* The path is where the files will be place with respect to the root directory
* Verify that files are sent and uploaded to the correct ftp folder


### SMS:
* Test the SMS with the seeds' mobile numbers
* For opt-in SMS, make sure the mobile or phone field is a dedupe group


