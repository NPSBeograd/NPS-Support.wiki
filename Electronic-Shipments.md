# 🔶 Overview

E-shipments in Business Central are electronic documents used to record and track the delivery of goods from the seller to the customer. They enable standardized and secure data exchange between the company and its customers through a digital format. The system integrates information about the goods, quantity, carrier, driver, and delivery address, allowing real-time transport tracking. E-shipments are created directly from the sales document and can be updated before sending, and the system also supports automatic status retrieval from the E-shipment Portal. This way, the delivery process becomes more efficient, transparent, and compliant with the applicable regulations of the Republic of Serbia.

# 🔶 Setting up E-shipments

By installing the E-shipment extension in a company, the basic and foundational—but crucial—settings required for its operation are automatically configured. These settings are already available in the system, and the user does not need to configure them manually. In the following documentation, we will go through these settings to familiarize users with what the installed extension includes and how the settings are organized, for a better understanding of its functionality.

## 🔹 E-document Services

On the E-document Services page, a service for E-shipment has been created. By clicking the New action, it is possible to create a new service. Within the service, the basic parameters are defined: Code, Description, Document Format, and Service Integration.

•	Code – A unique identifier for the service in the system.

•	Description – The name of the service that describes its purpose (E-shipment).

•	Document Format – Specifies the format and structure of the electronic document used when generating the E-shipment (NPS E-shipment).

•	Service Integration – Defines the method of exchanging the E-shipment with external systems or services (NPS E-shipment).


<img width="812" height="202" alt="image" src="https://github.com/user-attachments/assets/619b536f-171f-40e0-b56c-4c4c8d70ef47" />


<img width="639" height="540" alt="image" src="https://github.com/user-attachments/assets/673d2a67-58f3-442e-a35b-d62767947ef7" />



## 🔹 Workflow

In the context of E-shipments, the Workflow in Business Central is configured so that an E-shipment is created automatically but not sent automatically. This setup comes with the extension installation, so the user does not need to configure the workflow manually, and the documents will be ready for review or sending as needed by the user.


<img width="876" height="268" alt="image" src="https://github.com/user-attachments/assets/5258bb48-d795-4879-a502-e1aa006ffd8d" />


<img width="788" height="462" alt="image" src="https://github.com/user-attachments/assets/2a91d392-c0fb-40c7-b6fe-8eeaff116b73" />



On the E-document Services page, there is a service with the code ESHIPMENT, which will appear on the Workflow page in the E-document Service field.



<img width="788" height="435" alt="image" src="https://github.com/user-attachments/assets/7b46b78e-8f6a-43d5-98c1-baa8b223bbb4" />



# 🔶	Retrieving the API Key

After the extension has been installed, the next step is to configure E-shipments within Business Central. In the search field, enter E-shipment Setup to open the page where the necessary settings are applied. The API key must be retrieved from the E-shipment Portal, then copied and entered Business Central.


<img width="774" height="410" alt="image" src="https://github.com/user-attachments/assets/1711543c-4bde-42ed-971c-33fa7ab9adcf" />


<img width="850" height="243" alt="image" src="https://github.com/user-attachments/assets/1f1cd708-2cf8-4151-8de6-a56cfa46051d" />



On this page, E-shipments are configured in three steps. The first step is entering the API key, then by running the Set URLs to Default action, the appropriate URLs are configured, and finally, by checking the Enabled option, the E-shipment functionality is activated.



<img width="861" height="503" alt="image" src="https://github.com/user-attachments/assets/f2a9b66e-eabd-47e6-a2dc-45f77afbb1fd" />



# 🔶	Document Sending Profile

By installing the extension, a sending profile will be created in your company. Sending profiles for documents needs to be assigned on the Customer card. This profile will be used for all customers to whom E-shipments are sent, allowing the electronic document to be generated and subsequently exchanged with the customer.


<img width="1019" height="503" alt="image" src="https://github.com/user-attachments/assets/0faae5f8-4fb2-449c-953b-c53f1320689a" />



# 🔶	Ship-to Addresses 

It is necessary to define a delivery address on the customer if the customer has multiple addresses. A delivery address directory must be defined. The delivery address directory can be set up on the customer card, within the Ship-to Addresses action.


<img width="1019" height="467" alt="image" src="https://github.com/user-attachments/assets/2f3870f8-f6f2-48f1-9f42-62b0cc9f1a59" />



<img width="943" height="267" alt="image" src="https://github.com/user-attachments/assets/cbac770a-7257-44c5-b80f-92a09f7fd2a4" />



# 🔶	Shipment Methods

Shipment methods are also defined on the e-shipment portal, where the shipment method type is created in accordance with the applicable standard. It is now possible to select the desired shipment method from the drop-down list in the Shipment Method Type field.


<img width="911" height="263" alt="image" src="https://github.com/user-attachments/assets/37772b8c-2589-4ed5-af5e-dbc380c6d846" />



<img width="908" height="444" alt="image" src="https://github.com/user-attachments/assets/44dd8612-c100-4817-afd8-a4103a7e350b" />



## 🔹 Shipping Agents

It is necessary to define the shipping agent, i.e. the carrier responsible for transporting your goods. In the search field, enter Shipping Agents to open the list where the shipping agent must be defined. Be sure to also enter the vendor number.

In this way, the shipping agent’s vendor’s details such as the tax ID, company registration number, and address—will be transmitted when sending the e-shipment, so it is clear which party is performing the transport on your behalf.


<img width="936" height="270" alt="image" src="https://github.com/user-attachments/assets/8f80004e-3130-486d-86cd-08268dcf51df" />


## 🔹 Own Transport – Drivers


Drivers are defined in Contacts. In the Type field, select Person, then enter the first and last name in the Name field. In the E-mail field, enter the e-mail address with which the driver is registered on the E-shipment portal.



<img width="1019" height="518" alt="image" src="https://github.com/user-attachments/assets/812d4ea2-9b75-4129-98d6-f709a8f6495f" />



In the Fax No. field, you can enter the registration number of the vehicle assigned to the driver. On the E-shipment itself, via the Update Document action (explained later in the text), it is possible to change the default vehicle registration.



<img width="1019" height="481" alt="image" src="https://github.com/user-attachments/assets/d23382f7-0c38-42d3-a1d7-e56a7c5ea25a" />



# 🔶   Locations on Sales Documents

Selecting the location from which the shipment starts is an important step, as it determines the shipping address on the e-shipment. In the search field, enter Locations and select the appropriate warehouse – selecting the warehouse opens the location card. On the Address and Contacts tab, you need to enter all relevant information, such as address, postal code, city, country, and contact person.


<img width="806" height="312" alt="image" src="https://github.com/user-attachments/assets/94144c6e-c5e0-4543-84e3-c0ba70050ea1" />



<img width="1019" height="663" alt="image" src="https://github.com/user-attachments/assets/386f401b-475c-4962-b458-6e0d4b6dbaeb" />



# 🔶 	Posted Sales Shipment

When you create a sales document from which the sales shipment originates and for which the shipment has been created and posted, you can access the e-documents. In the search field, enter E-documents.



<img width="867" height="238" alt="image" src="https://github.com/user-attachments/assets/a7ef816f-327e-458f-ac06-8add4876a0cb" />



<img width="914" height="312" alt="image" src="https://github.com/user-attachments/assets/9c8abbc6-adf2-47f7-a530-f17db8c60ec5" />



When the list opens and you select your e-shipment, the Actions menu offers the following options:

1.	Update Document

2.	Validate Document

3.	Download PDF

4.	Get Changes

5.	Delete E-document



## 🔹   Update Document

Update Document allows you to enter data that has not been transferred to the e-shipment and add it before sending. For example, you can change the delivery method.



<img width="1019" height="361" alt="image" src="https://github.com/user-attachments/assets/11a4aee2-9f3b-48c7-8998-1c38a1a96c5b" />

In the Update Document action, you can enter the ID from the portal in the following cases:
•	when the document was sent directly from the portal,
•	or when the document was sent, but the ID has not yet been transferred to the BC system.
In these situations, the ID can be entered later using the Update Document action.
The ID is essential as it allows:
•	tracking and retrieving the document’s status,
•	as well as potentially canceling the document.

<img width="1019" height="862" alt="image" src="https://github.com/user-attachments/assets/8c3b9ede-87d4-4cd2-91ea-b6bf47bba8d2" />


## 🔹	Hazardous Materials

To activate the Hazardous Materials action on the list and enable further data entry for hazardous materials, the Contains Hazardous Materials option must first be selected using the Update Document action.

<img width="857" height="347" alt="image" src="https://github.com/user-attachments/assets/9fc29b8a-29cf-4240-a6de-29349c82d84f" />

<img width="757" height="460" alt="image" src="https://github.com/user-attachments/assets/32fa2499-d964-4776-bb8c-b2e63599bd85" />



## 🔹   Validate Document

This action checks the validity of the e-document before it is sent. Validation includes verifying all required structures and formats needed for electronic exchange, ensuring that the document complies with both the system and external service rules.


<img width="949" height="395" alt="image" src="https://github.com/user-attachments/assets/c66b3733-4429-4f64-887b-6607a1e3344a" />


After selecting the checkbox, the action will become visible and enabled for further data entry.


<img width="646" height="218" alt="image" src="https://github.com/user-attachments/assets/5a742e70-b1e3-4ec5-82bc-752c3010ba5c" />




## 🔹    Download PDF

The Download PDF action allows the e-shipment to be printed, if needed.



<img width="936" height="397" alt="image" src="https://github.com/user-attachments/assets/b82163c9-1cae-48cd-84fa-c3c92b867c0d" />


## 🔹   Get Changes

The Get Changes action allows you to download information about the customer’s receipt and review all e-documents associated with this e-shipment. This way, you can see the customer’s receipt, i.e., their response to your shipment, including the confirmed quantities and items.


<img width="936" height="426" alt="image" src="https://github.com/user-attachments/assets/1b50c0cd-85ed-48be-9c70-65e2ee8b0fe6" />


<img width="971" height="601" alt="image" src="https://github.com/user-attachments/assets/db11550c-4cfd-433f-80c1-3798de4c7cd0" />


<img width="667" height="252" alt="image" src="https://github.com/user-attachments/assets/8368dffa-abd6-4447-aef6-3e89869e2f27" />


After that, the customer’s receipt can be either accepted or rejected using the Accept or Reject actions.


<img width="1019" height="445" alt="image" src="https://github.com/user-attachments/assets/9b342680-1ac0-4338-a77e-6b68520c11af" />


<img width="1004" height="219" alt="image" src="https://github.com/user-attachments/assets/79db7a9c-4f45-44f2-9292-9b4cafb5942d" />



## 🔹   Delete E-document

This action allows you to delete the selected E-document from the system. Deletion is used when a document was created by mistake or does not need to be sent. After deletion, it is possible to create a new E-document for the same original document, ensuring process continuity and data accuracy.


<img width="1019" height="394" alt="image" src="https://github.com/user-attachments/assets/fef0c937-385a-4ffa-8f9b-94767be7fdc5" />


## 🔹 Send Document

The action Send Document is used to send the document to the e-Shipment portal.


<img width="884" height="344" alt="image" src="https://github.com/user-attachments/assets/cfbda068-2126-4a47-b990-c08f8c039224" />


After sending the document, the fields are populated on the Electronic Shipments Integration tab.


<img width="931" height="228" alt="image" src="https://github.com/user-attachments/assets/56102a91-8e76-4ca8-8c10-2985cdf28d92" />


## 🔹 Get Approval

Status can be retrieved using the Get Approval action, either from the e-Document list or directly on the document.


<img width="957" height="257" alt="image" src="https://github.com/user-attachments/assets/93a944c9-8a28-440b-a810-171e427df3b0" />


<img width="957" height="325" alt="image" src="https://github.com/user-attachments/assets/a99089d2-1fcb-4fb6-af0e-919c1e1f34f3" />


Statuses are visible both on the e-Document list and on the document itself, in the Electronic Shipments Integration tab.


<img width="1019" height="252" alt="image" src="https://github.com/user-attachments/assets/f6951f8d-ec9e-4554-8592-d83d3e1ecd0e" />


## 🔹 Completely Invoiced

Completely Invoiced is a field that is visible on the e-documents list and specifically refers to e-shipments. It enables the user to see from the list which delivery has been fully invoiced, that is, for which the sales process has been completed.


<img width="1019" height="193" alt="image" src="https://github.com/user-attachments/assets/b7c17d40-b24a-40a9-921b-8033b7fa2a03" />

