Welcome to the Inbound Elements Documentation Page!

Each type of Inbound Element can be found on the page with supporting documentation, QC processes and examples where appropriate.

# Table of Contents:
* [Purl Page](https://github.com/MindFire-Agency/Documentation/wiki/Inbound-Elements#purl-page)
* [Gurl Page](https://github.com/MindFire-Agency/Documentation/wiki/Inbound-Elements#gurl-page)
* [Microsite Workflow](https://github.com/MindFire-Agency/Documentation/wiki/Inbound-Elements#microsite-workflow)
* [Inbound Cloud Connect](https://github.com/MindFire-Agency/Documentation/wiki/Inbound-Elements#inbound-cc)
***


## Purl Page
### QC Process:
* Test all Landing Pages for responsiveness, and device/browser compatibility
* Test forms for client-side validation and submission
  * Hidden Fields
* Test pre-population

## Gurl Page
### QC Process:
* Test all Landing Pages for responsiveness, and device/browser compatibility
* Test forms for client-side validation and submission
  * Hidden Fields
* Make sure no pre-population on page 
* Review the goals and scores on the page events

## Microsite Workflow
### QC Process:
* Review the goals and scores on the page events
* Make sure the workflow matches clearly defined goals and expectations of the program/project
* Make sure the correct pages are connected
* Follow a standard naming convention (based off of IGNITE):
  * **Wave Pages:** W1LP1.html, W2LP1.html, W3LP1.html
  * **Secondary Pages:** W1LP2, W2LP2.html OR LP2.html
  * **Thank you/Third Pages:** W1LP3.html, W2LP3.html OR LP3.html

## Inbound CC
### QC Process:
* Use the correct template URL with variables (get from documentation for Inbound CC)
* Check that the JSCallbackHandler is formatted correctly based on the information you are gathering and sending to Studio (use a tool like Postman or Insomnia to test)
* Check that the CallbackResponse is there and formatted correctly. Helpful for debugging. 
* Check that the Inbound CC is published with any updates made to the configuration, and the corresponding integration updated with a new Identifier. 
* Check against Inbound CC documentation (in Agency HQ Docs & Files) (Add link)
* Check schedule
* Monitor stats

How-To (Out of date)
1. Login to the Studio Reporting Dashboard: https://studio.dashboard.mdl.io/api/Report/GetReport
2. Select any account you have admin priviledges for (it is recommended that you have an account that is just your name (ex. Audrey Wright) that you have admin priviledges for in order to assure that you can always build Inbound Cloud Connect JSON bodies).
3. Click “admin”.
![image](https://user-images.githubusercontent.com/68037586/177375487-621767a0-0382-4625-af10-f254a5c1df10.png)
