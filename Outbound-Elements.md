## Table of Contents:
* [Email](https://github.com/MindFire-Agency/Documentation/wiki/Outbound-Elements#Email) 
* [Direct Mail] (https://github.com/MindFire-Agency/Documentation/wiki/Outbound-Elements#Direct-Mail)
* [Direct Mail with Automated FTP Export] (https://github.com/MindFire-Agency/Documentation/wiki/Outbound-Elements#Direct-Mail-with-Automated-FTP-Export)
* [SMS] (https://github.com/MindFire-Agency/Documentation/wiki/Outbound-Elements#SMS)
* [Cloud Connect] (Push)(https://github.com/MindFire-Agency/Documentation/wiki/Outbound-Elements#Cloud-Connect)
* [Raw Data Extract] (https://github.com/MindFire-Agency/Documentation/wiki/Outbound-Elements#Raw-Data-Extract)
* [Data Processor] (https://github.com/MindFire-Agency/Documentation/wiki/Outbound-Elements#Data-Processor)
* [PurlDP] (https://github.com/MindFire-Agency/Documentation/wiki/Outbound-Elements#PurlDP)


***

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


### SMS
* Test the SMS with the seeds' mobile numbers
* For opt-in SMS, make sure the mobile or phone field is a dedupe group


### Cloud Connect (Push)
* Confirm and apply headers and authentication (if any - if no authentication type, select “None”)
* Select Method
* Select your content type
* Check that the Body is formatted correctly based on the data the recipient is expecting to receive (test with a tool like Postman or Insomnia)
* Check schedule
* Monitor stats


### Raw Data Extract
* Provide an email address to receive the zipped .csv file
* Under “Settings”, select your date range and Data Fields you’d like to receive
* Under “Criteria”, select the inbound or outbound elements you’d like to receive the data download for
* Schedule the RDE


### Data Processor
* Review and test the FTP folder path/username/password
* Review the mapping field. _Data processor is more sensitive in processing CSV files than the manual import process. Field columns must match fields in Studio (case sensitive). The CSV upload will fail if extra spaces or special characters are in headers. Most of the issues are because of the files' header or mapping._


### PurlDP