Welcome to the Inbound Elements Documentation Page!

Each type of Inbound Element can be found on the page with supporting documentation, QC processes and examples where appropriate.

# Table of Contents:
* [Purl Page](https://github.com/MindFire-Agency/Documentation/wiki/Inbound-Elements#purl-page)
* [Gurl Page](https://github.com/MindFire-Agency/Documentation/wiki/Inbound-Elements#gurl-page)
* [Microsite Workflow](https://github.com/MindFire-Agency/Documentation/wiki/Inbound-Elements#microsite-workflow)
* [Inbound Cloud Connect](https://github.com/MindFire-Agency/Documentation/wiki/Inbound-Elements#inbound-cc)
  * [Inbound Cloud Connect How-To](https://github.com/MindFire-Agency/Documentation/wiki/Inbound-Elements#how-to-out-of-date)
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

### How-To (Out of date)
1. Login to the Studio Reporting Dashboard: https://studio.dashboard.mdl.io/api/Report/GetReport
2. Select any account you have admin priviledges for (it is recommended that you have an account that is just your name (ex. Audrey Wright) that you have admin priviledges for in order to assure that you can always build Inbound Cloud Connect JSON bodies).
3. Click “admin”.
![image](https://user-images.githubusercontent.com/68037586/177375487-621767a0-0382-4625-af10-f254a5c1df10.png)
![image](https://user-images.githubusercontent.com/68037586/177375551-6e28bcd5-c114-486d-ad0f-c79355b71160.png)

4. Click “cloud connect utilities”.
5. Click “Inbound”.
![image](https://user-images.githubusercontent.com/68037586/177375615-f19da663-e1f9-4359-80dd-2935c9619158.png)

6. Once on the Inbound Cloud Connect tab, you can build the template for your JSON body for the Inbound Cloud Connect. 
The first field you enter is your dedupe field; using email as your dedupe field is typically recommended. 
The exact Studio field name will go in the left inputs, and the field of the incoming data (the response) will go on the right.
These right side fields will be the response Studio receives from the outside source containing the data to be imported. You will type the field name ONLY here - Studio will do the rest! 
Make sure these fields match EXACTLY with what they correspond to for consistency and accuracy.
![image](https://user-images.githubusercontent.com/68037586/177375767-fe160bc7-d507-4510-afa6-1c43cb183804.png)

7. Once all fields have been mapped that will be coming in to Studio, click “Get Template” and scroll down to copy your JSON body template. This will be what you put in your Inbound Cloud Connect in Studio. 
![image](https://user-images.githubusercontent.com/68037586/177375791-b4a6dd07-b836-48c0-b2da-e33848f73e03.png)


8. In the desired account and program in Studio, drag a Cloud Connect element onto your workspace. Click on the element, navigate to the “Configuration” tab, and make the following changes: 
  a. URI (Copy and paste this string EXACTLY. You no longer need to make dynamic changes to the URI upon each CC update.):  http://studio.afw.mdl.io/api/OutboundApp/AppCallback?serviceTypeId=2019&identifier=##identifier##&accountId=##accountid##&outboundId=##outboundid## 
  b. ContentType: Json 
  c. Authentication: None 
  d. Method: POST

9. Scroll down to the “JsCallbackHandler” header and paste in the template that you built in the Reporting Dashboard. Double check that this pasted correctly and matches what was created in the Reporting Dashboard.
![image](https://user-images.githubusercontent.com/68037586/177376001-e29c2f24-f974-4d75-bb92-2f02babc2fee.png)

10. In the CallbackResponse field you can enter a simple success message such as the following: 
{“Response”: “The lead was imported!”}
 You can also use this field to write more detailed success messages that log back what data was specifically received by Studio or other uses.

11. If your Cloud Connect is firing off further events in Studio then Connect your Cloud Connect element to the appropriate Trigger and navigate to the “Monitored Events” tab of your Trigger. Select “201912”. This is the event that Studio looks for in a successful Cloud Connect fire. 
![image](https://user-images.githubusercontent.com/68037586/177376091-43ea6e62-7859-4e21-b410-5815de3a067a.png)

12. Schedule the element and publish the program. Follow the following steps in order to build out the URI to be used in a Zapier integration.

**BUILDING THE URI**
1. Next is to build the actual URI in the configuration for the Inbound CC. Navigate to the Studio Admin portal in your browser. Click the “Schedule’s Activity” tab and select Cloud Connect in the first drop down, enter the desired Account ID in the second input and enter the schedule ID associated with the schedule you had set. Click “Get Schedule Activity”.
![image](https://user-images.githubusercontent.com/68037586/177376189-c6919638-4200-42b7-8ce8-7fd02c53d247.png)

2. Scroll to the right to find the “Outbound ID” and “Identifier” headers. Outbound ID will go in the appropriate spot in the Cloud Connect URI and the full Identifier will go in the appropriate spot in the Cloud Connect URI. (Ex: https://studio.afw.mdl.io/api/OutboundApp/AppCallback?serviceTypeId=2019&identifier=31541_10314_637689548551013789&accountId=31541&outboundId=55) This is your new URI for the Inbound CC when used in an outside component of the integration.
![image](https://user-images.githubusercontent.com/68037586/177376225-c3c90ae1-c636-4431-9d0d-5490b6642d9e.png)

**INSTRUCTIONS TO USE INBOUND CC IN A ZAPIER INTEGRATION**
1. In order to use the Inbound CC in a Zapier integration, you must add a “Webhook” step in your Zapier workflow. Select “POST” in the Action Event drop down menu. Click “Continue.”
![image](https://user-images.githubusercontent.com/68037586/177376259-962cdce4-9846-4b98-9a3b-4d9d8265053a.png)

2. Next you will set up your action. In the URI field, paste the URI you created for the Inbound CC (NOTE: this is what you will update each time any changes to the Inbound CC are made and you have a new URI).

3. For Payload Type, select “Json”
![image](https://user-images.githubusercontent.com/68037586/177376343-52065ed1-943f-473b-adc8-c42d003ade3d.png)

4. Next you will map your data (see above screenshot for reference).  The fields on the left-hand side correspond with the names appended to the response of your JSON template. The fields on the right will be selected from the form fields coming in to the webhook (Ex. Facebook Lead Gen ad, LinkedIn Lead Gen ad, etc).

5. If you have sent test data through from a form in your initial step, you can now click “Test”. If successful, you should see your response message in Zapier that you had included in your Inbound CC element.
![image](https://user-images.githubusercontent.com/68037586/177376387-d29f225b-42cd-4410-ad4c-76ec6a51b4fb.png)

6. Please verify your test was successful by searching for the test contact in Studio (if submitting a test contact that already exists, make sure to delete the seed contact from Studio before testing OR submit test data that does not exist in Studio. Otherwise your import will fail due to the dedupe criteria you set up in your Inbound CC template).

7. Sweet! You’ve successfully integrated your Inbound CC with your Zap!
