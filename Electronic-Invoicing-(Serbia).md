# 🔶 Overview

**NPS Electronic Invoicing Microsoft Dynamics 365 Business Central**

 
In accordance with electronic invoicing the direct communication with the System of Electronic Invoices (Serbian: SEF) is enabled through invoice exchanges between companies (both public and private).

Sending of sales invoices and receiving of purchase invoices is both done through official Web services that are provided by the Tax Administration. The prerequisite for application of this method of communication is that the company must be registered on the SEF portal based on a certificate held by an authorized person who has the ability to apply for a tax return.

After registering on the SEF portal, it is necessary to setup system settings (Microsoft Dynamics 365 Business Central) according to the steps further explained in this manual.
Also, this instruction includes the steps to be followed in operational work with documents.

Types of documents to be either received or sent are:

•	Invoice or prepayment invoices

•	Finance charge memo

•	Credit memo or correction of prepayment invoices

•	Final invoice (after prepayment invoice)



| Feature | Description | Release |
|--|--|--|
| [Import package](https://github.com/NPSBeograd/NPS-Support/wiki/Electronic-Invoicing-(Serbia)#-import-package) | The package import is used for importing tables | 20.5|
| [Settings](https://github.com/NPSBeograd/NPS-Support/wiki/Electronic-Invoicing-(Serbia)#-settings) | Settings for further use of E-invoices | 20.5| 
| [Work with documents](https://github.com/NPSBeograd/NPS-Support/wiki/Electronic-Invoicing-(Serbia)#-work-with-documents) |Process of creating sales invoices, prepayment invoices, purchase invoice, credit memo. | 20.5| 
| [Other functions](https://github.com/NPSBeograd/NPS-Support/wiki/Electronic-Invoicing-(Serbia)#-other-functions) | Batch invoices sending and automatic get  sales invoices status. | 21.0 | 
| [Individual and Summary VAT](https://github.com/NPSBeograd/NPS-Support/wiki/Electronic-Invoicing-(Serbia)#-individual-and-summary-vat) | Individual and Summary VAT records are an integral part of the Electronic Invoicing System and are used for recording sales invoices that were not sent as E-Invoices.  | 22.0 | 
| [Electronic records of previous VAT](https://github.com/NPSBeograd/NPS-Support/wiki/Electronic-Invoicing-(Serbia)#-electronic-records-of-previous-vat) | This system enables the submission of data on previous VAT through the Electronic Invoicing System. | 24.0 | 

# 🔶 Import package

Retrieving the package is not mandatory if you are using only the NPS e-Invoice extension without the NPS Localization. You can use the NPS e-Invoice extension independently, without the NPS Localization. If both extensions are installed, the package must be retrieved, since it contains VAT tables that apply only when the NPS Localization is present.

Importing the e-Invoice package involves loading tables containing data for both the individual and summary VAT registers, as well as the electronic register of input tax. During this process, the VAT settings for the specified registers in the package will be automatically populated.

The package import is performed through Assisted Setup, where you select Set up NPS SEF from the list.

<img width="273" height="422" alt="image" src="https://github.com/user-attachments/assets/0572b640-9b49-4673-928c-f81d5ba2c95b" />

<img width="813" height="218" alt="image" src="https://github.com/user-attachments/assets/b1f1e820-51e0-4283-be91-34a34b240778" />

It is mandatory to check the box - I accept the warning and privacy notice, and then select the Next action.

<img width="520" height="480" alt="image" src="https://github.com/user-attachments/assets/a62172a8-bbf9-4b92-8c5f-af2e838e014d" />

Select the data type – NPS SEF – and then choose the Next action.

<img width="547" height="506" alt="image" src="https://github.com/user-attachments/assets/2cc68649-0874-442f-a5b7-20fe76e21b98" />

Start the Downloading Package action by selecting this option. A prompt will appear: Do you want to save the package on your client’s computer?

•	If you select Yes, the package will be downloaded and saved on your computer.

•	If you select No, the package will not be downloaded to your computer but will remain available for import into BC.


<img width="643" height="411" alt="image" src="https://github.com/user-attachments/assets/e7d47db5-f921-4e72-9686-5d9c8815946d" />

<img width="521" height="178" alt="image" src="https://github.com/user-attachments/assets/914b7b9d-9f70-4950-bc3d-24bee8625aea" />

In the next step, select the Apply Package action to load the configuration data into the Business Central tables. This will apply the package and automatically populate the data in BC. Then, proceed by selecting the Next action.

<img width="628" height="581" alt="image" src="https://github.com/user-attachments/assets/86930140-6336-4534-94c3-ff3519938df7" />

<img width="627" height="586" alt="image" src="https://github.com/user-attachments/assets/22c79df4-5326-4a18-b622-74f91975e86b" />

The package import will take a few minutes. After that, you can proceed with further setup.

# 🔶 Settings

 ****1.** Obtaining of API key**

After registering on the E-fakture portal you need to select the "API management" section from the “Settings” menu.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5bc6fe29-a500-4b0e-b6a3-61fd8c639da4.png)


Once the new page opens you need to toggle the “Active” button and copy the autogenerated password from the “Authentication key” field into the “API Key” field in the E-Fakture service settings within 365 Business Centre.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-16cfa0a6-b72f-4687-a617-7a0d908a96a2.png)

After the settings have been adjusted, the user does not have to log into the E-Fakture portal in order to send an invoice since they will be able to regularly create and post documents through Business Central as usual. Logging into the E-Fakture portal is only necessary if there arises a need for more detailed document checks or changes to the settings.


 **2. Service Connections**

After the API key is obtained it is necessary to enter said API key into further settings in Business Central. By entering the Service Connections search you are to select EIN e-Invoice setup.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e942648d-0509-4dd3-8850-2abbd46cf46e.png)

A new page for entering the API key will appear. If the API key is entered incorrectly, the system will display an error.

![image](https://github.com/user-attachments/assets/632561bb-edf5-43c0-9f6b-b73e3b82bd9a)

After selecting it a new page for setting URL addresses opens and the entry is made by clicking the Set URLs to Default, and subsequently by confirming the Enabled function via the toggle button.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-62729b72-73f2-4727-8283-a962e235c427.png)

In the same setting, in the Treasury section, fill in the data essential for integration with the treasury. In the Treasury section, enables us to send created invoices to the central register of invoices. The fields should be filled in as shown in the picture. The Fields are filled in by clicking on Set URLs to Default.

- KJS Usergroup : guests
- KJS Username: guests
- KJS Password: guests
- KJS Types for Sending in CIR: 0,1,2,4,5,6,9,10,11 – KJS is entered, which will be sent to the Central Register of Invoices. Every customer who has a defined KJS number on their card will be sent to the Central Register of Invoices.
 
![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-8d82582a-0c07-43af-8ec8-76dbc9b79359.png)

**3. Get Units of Measure**

To ensure standardization of unit codes, the SEF portal defines the possible units of measure that will be used when creating invoices. To enable document exchange between NAV/BC and SEF, it is necessary to standardize the units of measure in the Units of Measure table. These can be got from the E-Invoice Settings page -> Actions -> SEF -> Get Units of Measure.

![image](https://github.com/user-attachments/assets/4c615cae-1da5-429a-9204-06bec1a6ea17)

When you access the Units of Measure table, you will see all the get units of measure with the International Standard Code.

![image](https://github.com/user-attachments/assets/d8aca06a-d483-4199-b620-db379282fc24)

**4. Electronic Documents Formats**

To access the formats, you need to set the following: Type the keyword Company Information in the search bar and set the user experience to premium. The following image represents the tab page that will open after the search.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-4b77b051-e3a2-4432-a23f-1e6131d91904.png)

For the purposes of automatic sending of invoices during posting, it is necessary to set up profiles for sending on each individual customer's card, explained below. In order to create a profile for sending documents, you first must create an electronic document format. In the quick search find Electronic Documents Formats and create a sales invoice and sales approval format as follows.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5566e7e2-0c61-4c28-8a4a-082ee59608ed.png)


Enter the format code and select the sales invoice/sales approval and the corresponding object ID, as shown on picture below (For code unit IDs - NPSEIN Generate File, and for delivery code unit IDs - NPSEIN Integration)

Note: It is mandatory that both invoice and approval have the same code in order to be linked with a sending profile.
 
The next step is creation of Document Sending Profiles. In the search bar type Document Sending Profiles and create a new profile by clicking the “New” button.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b11b9825-84eb-4147-9ec5-6f1f3ec3ed55.png)

Assign a code to it and choose Document Exchange Service and a format that was previously created in Electronic Document formats, as shown on picture below. By default, the check mark signals that the sending profile will be incorporated for all customers, unless a different sending profile is set in the customer card itself.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-419fb435-b805-4e6d-aa92-9115bb62b53f.png)

Afterwards, in the general section of the customer card, in the sending documents profile field select the created E-Fakture profile.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-c4306fe2-a8f6-463d-88e2-0e89db6981a9.png)

All customers’ cards whose profile is set up in this way can send e-invoices during posting by selecting the Post and Send option. If this setting is not set, sending can be done in one of the following two ways:

 1. From the list of posted invoices (in the quick search, type posted sales invoices to get a list) it is necessary to mark the invoice on the list, as shown in picture.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-04ca54b7-66b2-41af-b43f-1a3f1d3b8e85.png)


2. From the very posted document itself (the posted document is opened by clicking the invoice number from the posted invoices list), as seen in the picture below

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-4f81cc5c-849c-4034-ac47-489e48bdab16.png)

In both of these cases, sending is always initiated from the Actions -> Electronic Invoicing -> Send Sales Invoice

 **5. VAT Posting Setup**

On the VAT posting setup, each combination of VAT posting that is used for invoicing should be marked with a corresponding letter in the "Tax category" field. In the search, type VAT Posting Setup, select the VAT Business Post. Group and add the tax category on the VAT posting setup tab itself, as in the picture.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-25bdf9dd-9ad5-4ad4-8569-29f4e174bb94.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5bd17c6c-0e0b-429c-8f75-911cf8111d08.png)


According to the current Tax Administration instructions, VAT categorize are defined in the following manner

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-98cd96bd-e16e-484a-a7a5-0e19bf3ea8ed.png)

Based on the previously listed categories, the settings should be set so that 20% VAT can indicate the letter "S", exemption from VAT can be indicated by the letter combination "AE", etc.


**6. VAT Product Posting Groups**

In the case of a sales invoice with a line of 0% VAT, it is mandatory that the code of the article of the law according to which the right to calculate VAT of 0% is acquired is entered in the description of the product posting group for VAT on the group used when posting invoices with 0% VAT. The code must be entered in the exact format mandated by the Ministry of Finance.

In the search type VAT Product Posting Groups, find your code for exempt VAT calculation on the list and change the description as shown in the picture.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-8adc8dbd-a530-4198-b5e9-af29e95f8cb3.png)

After this setting, you move on to the setting of posting for VAT, where the corresponding tax category is entered (from the previous chapter). It is necessary to set a category for the VAT Posting Business group (in the example it is KDOM) and the VAT Prod. Posting Group (in the example it is OSLPDV). Shown below.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a73f2ccd-d033-4ba9-b388-210d9baa6545.png)


 **7. EU country/region code**


As the working principle of E-Fakture is based on the exchange of data that is in accordance with the European exchange system, the country codes must also be defined according to precisely mandated standards. Until now, the encryption standards of the countries were not taken into account, so the existing codes cannot be changed. In the search, type the country/region because a new setting is required in the fields:

•	EU country/region code - Since the exchange of invoices is done only with domestic customers, this field must be filled in only for the country of Serbia, so the abbreviation in this field should be "RS".

•	VAT scheme - Also, for Serbia, fill in "9948".

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-2d0dde98-0a34-4f28-8ee3-81630287db2f.png)


If the exchange of invoices is extended to other countries, the same setting must be made for each new country.

 **8. Customer Card – Public companies**

If we work with clients who are public companies (they have a JBKJS number - a unique number of users’ of public funds), it is necessary to fill in their cards with JBKJS number as well as the PIB number. JBKJS is transferred over from the Treasury Administration portal into the JBKJS field in the customer's card.

All customers who have a KJS Type defined on their card will be sent to the Central Register of Invoices.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-76bf5d7a-b512-468f-a3f8-43a5da3b08aa.png)


# 🔶 Work with documents

##  🔹 Purchase
  **1. Get Purchase Invoice**

In order to get electronic invoices from the portal, we enter Purchase e-Invoices in the search box, then select Electronic Invoicing -> Get purchase invoice from the Actions tab.


![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-715da585-c6bd-43d2-8de0-cabc18a7095b.png)


After confirming that we want to get invoices from the portal, a new window pops up giving us the option to choose which invoice we want to retrieve.


![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-69589da0-03c2-4ed5-85f2-2a1e0b8ad86a.png)


If we want to get an individual invoice, we enter the ID found on the portal in the designated field. The ID for the individual purchase invoice can be copied from the URL, as shown in the picture.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-1de56b31-ce14-45d6-a8a2-89bce70644a6.png)


Once the process is complete, you get a confirmation that it was successful, as shown in the picture.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-f085c079-c879-4d50-910f-77594a07083f.png)

When we open the retrieved invoice (2x click on the invoice) in order to accept it, we start the process of posting the purchase invoice. In addition to accepting, we also have the option of rejecting incoming invoices on the same page.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-0a01a0d5-8fcd-466d-a94a-cbd8d023696b.png)

After accepting it, we will receive a confirmation message, as shown in the picture

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a521d5fc-eac1-4b2b-b6bd-43e379a7ddfb.png)

 **2. Create incoming document** 

After the invoices have been retrieved from the portal, we create the incoming document from the same page where we confirmed the acceptance of the invoice by clicking on the function Related -> Incoming document -> View document, as shown in the picture.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-fc5841d3-0366-4bf4-b9dc-21c2090f3655.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-ea1bee4c-dbde-4a71-b592-317dd0fcdf75.png)

Once the window opens, we get a document for posting by clicking the record.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-dca8671e-c999-497e-b2e3-b537386a95af.png)

After entering the lines, we can post the document.

##  🔹 Sales

The process of creating sales invoices is done in a standardized procedure by entering sales invoices in the search bar and creating your new sales invoice for the respective customer. For the purposes of sending the data specification together with the sales invoice/order document, it is necessary to define the tax liability method field. The tax liability method field is located in the output document in the electronic invoicing section. The field gives us following options to choose from: trade date, issue date, payment date.

The standard value is set to "trade date" which means that the invoice will be submitted to the portal in the tax period with the date the document is posted in the system.


![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-935e8273-5c65-4b8d-b5be-03ccc6a95a3a.png)


After filling in both the header and invoice lines, by clicking on “Post and Send” the invoice is posted and sent to the E-Fakture portal. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-407943b5-4f07-4178-a4db-04c2d308f166.png)

If the sending of invoice is successful, after posting, l the system will provide information about the document being successfully sent.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-517de80c-34ae-4abe-b287-ca5eac9204eb.png)

If the posted sales invoice we intended to send over to the E-Fakture portal is rejected during sending the system will report an error, depending on what the error is.


![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-fab6142c-9ee1-4837-ab70-d877ba5268df.png)

In the same (posted) document, located in the electronic invoicing section, there are fields showing the sending status and the code under which the invoice was registered on the E-Fakture portal.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-0f32d7ca-7ed0-4405-957d-c16b8079ec53.png)

**The E-Invoice error text field** - shows the description of the error if the invoice was not successfully sent                                   
**The E-Invoice status** - Shows the eInvoice statuses on the E-Fakture portal (Sent, Cancelled, Rejected, Approved...)

##  🔹	Update Document

On the posted sales invoice, there is an Update Document feature that allows you to enter the Sales Invoice ID into Business Central. This feature is used exclusively for invoices that were manually entered on the E-Fakture portal.

For such invoices, the ID assigned on the portal can be manually entered into Business Central using the Update Document function.

<img width="800" height="301" alt="image" src="https://github.com/user-attachments/assets/432b9d87-c58d-4a63-8523-bd598908fa5f" />


<img width="1008" height="425" alt="image" src="https://github.com/user-attachments/assets/96f91edf-978d-481d-b98d-af43466ad504" />


Sales Invoice ID - The code retrieved from the E-Invoice portal is depicted in the image


<img width="735" height="258" alt="image" src="https://github.com/user-attachments/assets/a31ee625-b67d-4f72-a558-7c05313b1405" />


##  🔹 Get invoice status 

Once the invoice is sent to E-Fakture, the first status of the invoice reads "Sending". When the customer either approves or rejects the invoice, this document gets a new status on the portal, but this does not mean that the status of the invoice in Business Central will change at the same time. The status of the invoice can be updated by clicking the "Get invoice status" command in the posted document. On the action tab, select Electronic Invoicing, followed by Get Invoice Status.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-2462abf9-3c23-4490-8a20-0fe603ad7855.png)


If we want to get the status of several issued invoices, we can do so from the list of posted invoices by selecting several invoices from the list, also on the action card, as shown below.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-1838da60-1f41-4b0b-b61d-a56df6c91ee5.png)

After getting the status, the system will confirm that the processing is completed as shown in the picture.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-670e80ae-55fd-4b92-afda-07c2eda842a8.png)

If our customer is a public company, both PIB and JBKJS numbers are sent from the customer’s card, on the basis of which SEF will then make the transfer to SUF (Serbian: SUF - Invoice management system).


##  🔹	Do not send e-invoicing

Do not send E-Invoice is an enhancement that allows you to mark which document you do not want to send to the E-Invoice portal. This field enables us to designate which document (invoice or credit memo) we prefer not to transmit to the E-Invoice portal.

When we are on the list → Posted Sales Invoices → Update Document→ Do Not Send e-invoice

<img width="757" height="247" alt="image" src="https://github.com/user-attachments/assets/4ba91597-dace-4143-9261-8860fbdae31f" />

<img width="779" height="424" alt="image" src="https://github.com/user-attachments/assets/df8e21a5-ee7d-402e-9a79-233bde63eff5" />

<img width="1008" height="285" alt="image" src="https://github.com/user-attachments/assets/65f00218-d582-42a5-bc01-5f42ff83e134" />


##  🔹 Add Comments to Sales Invoices


To include a specific comment on a sales invoice:

- Use the Comment action.

- The comment will be displayed on invoices sent to the E‑Invoice portal.

- This means the customer will receive both the invoice and the comment.

- The Comment field can be used to reference a specific legal provision, depending on the clauses required for inclusion in the document.


<img width="801" height="277" alt="image" src="https://github.com/user-attachments/assets/3e91d164-4c5d-41b4-ac64-9318e8812c45" />


Comment Field (Character Limit)

• 	The Comment field has a limited number of characters.

• 	To include longer text, you can enter the comment across multiple lines.

• 	The comment will still be displayed on invoices sent to the E‑Invoice portal, ensuring the customer receives both the invoice and the comment.


<img width="1008" height="236" alt="image" src="https://github.com/user-attachments/assets/af91ff71-61fa-426e-9d49-a7c2202f25d8" />


<img width="665" height="607" alt="image" src="https://github.com/user-attachments/assets/00f09b87-41b8-46a7-95aa-86c57c5e75ea" />



##  🔹  Debit memo

This type of document is created in the same way as a sales invoice. The only difference is that the document must be marked as a “Debit Document Type” by toggling the "Debit document type" button in the sales invoice’s electronic invoicing section as shown in the picture.

We always select the invoice related to the debit memo, the invoice whose value should be increased by the amount of the debit memo. When we marked that it is Debit Document Type, we must select Source Invoice No. or to enter a date (period, month, day) in the Date Period field. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-8ea822c6-a740-4deb-9c0a-372ac8baf794.png)

The further steps of filling out and posting the document are identical to regular invoices.

##  🔹 Prepayment invoices


When it comes to working with the prepayment invoices given to the customers, it is necessary to set the tax category in the VAT Posting Setup field, as shown in the picture. Enter the VAT posting setup in the search section and when you find a line with the customer VAT Bus Posting Group (in the example, KDOM) as well as the VAT Product Posting Group (in the example A10 and A20), in the Tax Category, it is necessary to enter category S.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-893a0dfb-92a8-4e6c-adab-dc8248994c6f.png)


The process of creating a prepayment invoice remains unchanged. The header of the document as well as the lines with the amount of VAT are filled out. The E-Fakture portal will recognize that a payment invoice is being sent as the document is marked as “prepayment” in the part where the payment is linked to the prepayment invoice. When creating a prepayment invoice and before sending the invoice itself, it is necessary to set the Tax Liability Method in the electronic invoicing section. When it comes to the prepayment invoice, the payment date is selected, as shown in the picture.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-45323bd3-cdbf-4ee0-85c1-412c5d284519.png)

 ##  🔹 Credit memo


The creation of a credit memo also remains unchanged. If the memo is created by copying the sales invoice, in the credit memo header, the field called "Applies-to Doc. No” is filled out with the invoice number to be reversed/accepted. The same number that is filled in Applies-to Doc. No will be filled in independently in the Electronic Invoicing section in the Source Invoice No field.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/1d140520-5747-45cd-9ff6-f46992380be0)


Date Period - enter the date or previous (months). Date Period will be filled in if we do not have filled in Source Invoice No. When we have the Invoice Source field filled in, we don't need to fill in the Date Period field.

After filling in the header and rows, the memo can be posted further and then sent to the E-Fakture portal.

In order to successfully create a credit memo, it is necessary that the account we want to reverse is in the accepted status accepted by our customer. When the account has the status approved, then it is possible to make a correction, i.e. reduction or desk account.

# 🔶 Other functions

##  🔹 Send Sales Invoices

Sending a number of invoices simultaneously is possible from the list of Posted sales invoices. It is necessary to select the desired invoices and select the Send sales invoices option located on the Actions tab in the Electronic invoicing section.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-19357bf4-aab9-4801-b902-cb22f7190875.png)
 

##  🔹 Get Purchase Invoice on Date

Get a number of invoices simultaneously is possible from the E-invoices Purchase list. Select the option Get Purchase Invoices on Date, which is located on the Actions tab in the E-invoices section. Invoices are always got for the past day, or you can choose from - to (from some day to yesterday). The date filter always excludes today when it is Get Purchase Invoices.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-d6de8adc-cc5c-4f69-8e3e-3836c561d078.png)

**![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b609769c-7f17-4b61-a299-0d6ada089516.png)**
![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-24c925b5-1744-488d-a0b3-bf44188d2b36.png)

##  🔹	Get the PDF whit details

The Get PDF with Details function also allows you to retrieve the QR code for the invoice you retrieved.

<img width="811" height="561" alt="image" src="https://github.com/user-attachments/assets/9c590e5b-ef99-4ac7-b157-b4df92b1c78e" />

When getting the invoice, you will always receive a PDF without details and a QR code.
This action will replace that PDF with a new one that contains more details, including the QR code.

When you run the action, you will receive the following messages:

<img width="621" height="209" alt="image" src="https://github.com/user-attachments/assets/ffc3ad82-257e-4e89-ad2e-22c046b2c3d8" />

<img width="620" height="205" alt="image" src="https://github.com/user-attachments/assets/c68f9a94-5d05-4916-84f1-058a31daf2c6" />

<img width="618" height="212" alt="image" src="https://github.com/user-attachments/assets/09e47d4b-f6b8-4ec4-86a9-eae9124244fb" />

<img width="1008" height="415" alt="image" src="https://github.com/user-attachments/assets/43118115-97ce-46d4-bdb4-01c8b356c3c5" />

Along with the standard PDF of the purchase invoice containing all elements, additional details with the QR code will also be retrieved.

<img width="657" height="631" alt="image" src="https://github.com/user-attachments/assets/f5157fee-529b-4094-ba98-555186b051e3" />


##  🔹 Job Queue Entries

For automatic retrieval, you need to set up Create Job Queue entries that get the statuses from the portal at a certain time. In the search, type Service Connections -> E-invoice setup -> Actions -> Job queue -> Create Job Queue Entries, as shown in the picture.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-9d075713-25a8-4204-af9c-3710e4f586d6.png)
![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-68ec2984-40f9-45bb-95cd-4b66c97d631b.png)
![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-2ffa5bb6-9d47-4e23-87f3-c82914adcf66.png)

In the Job Queue Entries card, for the “Start Time” field fill in when the action will be launched for the first time during the day and the “End Time” after which the action will not be launched. In the “No. Of Minutes between runs” field, enter the idle time between the two action starts. After the “Job Queue” has been created, click the “Get Status to Ready” option which finishes the setup, as shown in the picture.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-6c372713-a144-425c-8015-1121071a154c.png)


# 🔶 Individual and Summary VAT

In the e-invoice settings, the following URL addresses are retrieved via the API key:

•	Post Single VAT Path: api/v2/publicApi/vat-recording/individual

•	Post Summary VAT Path: api/v2/publicApi/vat-recording/group

•	Cancel Single VAT Path: api/v2/publicApi/vat-recording/individual/cancel/%1

•	Cancel Summary VAT Path: api/v2/publicApi/vat-recording/group/cancel/%1

•	Summary VAT Records No. Series: Specify the No. Series to be used for Summary VAT Records

![image](https://github.com/user-attachments/assets/339c33b0-60fb-4113-810b-48dc8b89d88f)


![image](https://github.com/user-attachments/assets/b5afbe56-3f60-40f0-a856-f7cbdf38e4c7)

##  🔹	VAT Books

In addition to the obligation to issue electronic invoices, electronic invoices also require the electronic recording of VAT in the electronic invoice system. Summary and Individual VAT Records are an integral part of SEF and are used for recording outgoing invoices that were not sent as an e-invoice.
To proceed, search for VAT Books, and within that page, open VAT Books for the purpose of sending individual and summary VAT records.

•	Individual VAT Record – Sales

•	Individual VAT Record – Purchase - Transaction

•	Individual VAT Record – Purchase - Advance Payment

•	Individual VAT Record – Purchase - Increase

•	Individual VAT Record – Purchase - Decrease

•	Summary VAT Record

For individual records and basic transactions, fill in the tag name with 1, for advances use 2, for increase documents use 3, and for decrease documents use 4. Then, in the VAT Registration Type column, select whether it is an individual or summary record.

![image](https://github.com/user-attachments/assets/0c446cf1-6f4c-492f-b467-bbaad5e3017f)


##  🔹	Column Name Setup 

To adjustment, in the Column Name Settings section, it is necessary to fill in the Tag Name. Below is a list of tags that should be configured for each VAT book in the case of individual and summary records.

![image](https://github.com/user-attachments/assets/611677e6-92a8-46e3-a2cd-196de891e37f)

![image](https://github.com/user-attachments/assets/98fdef3e-3dd0-4c09-9b38-9e74f2a0b045)


•	Individual VAT Record – Sales

![image](https://github.com/user-attachments/assets/f8e69035-e2b5-4239-bdce-a2486525832a)

•	Individual VAT Record – Other Books

![image](https://github.com/user-attachments/assets/0b696f4a-eeb6-4ed7-a5a2-6e2b247d98d8)

•	Summary VAT Record

![image](https://github.com/user-attachments/assets/60587a47-9682-45e1-a863-1145dc7b4253)


##  🔹 VAT Book Groups

In the VAT book group settings section, changes have been made to the configuration of the individual record – Basic Transactions. In this record, it is necessary to add the tag name in the form of a three-digit number prescribed by the technical documentation. Additionally, within the summary record, changes have been made to the book groups, so it is now necessary to create new groups according to the list provided below.

![image](https://github.com/user-attachments/assets/255dd4de-8158-400f-9ebb-fdcc899d3412)

•	Individual VAT Record – Sales

![image](https://github.com/user-attachments/assets/c1a6c482-c7f9-4ddf-9312-4429df8fa7dd)

•	Individual VAT Record – Other Books

![image](https://github.com/user-attachments/assets/dd954b98-d85c-454b-ae37-6cdc8e4d7145)

•	Summary VAT Record

![image](https://github.com/user-attachments/assets/3772ce0c-897a-4de5-b394-24fbef96b74e)

##  🔹	VAT Book Group Identifiers

For each VAT book group, it is necessary to configure which identifiers belong to that group. For each identifier, the description field must be filled in.

![image](https://github.com/user-attachments/assets/271cef85-d037-476a-a8da-0cf2f928f50b)

![image](https://github.com/user-attachments/assets/89788e1c-9148-4a09-a93d-47b88de69821)


##  🔹	Vat Book Setup

For each book, group, and identifier, it is necessary to configure which amount from the VAT items is sent to which field in the records.

![image](https://github.com/user-attachments/assets/11e80b0a-bc0a-4aa0-807c-d66dc900edec)

![image](https://github.com/user-attachments/assets/68390515-6f8e-4e00-9fba-844e3ee35f25)


##  🔹	Credit Memo - Individual VAT


If you want to cancel an invoice that should not appear in the individual VAT record, whether it's a sales or purchase invoice, you need to use the Cancel function on the posted invoice.


<img width="595" height="320" alt="image" src="https://github.com/user-attachments/assets/ccddcf34-930d-4d2d-91f7-4cf38b3c1781" />


1.	The Cancel function posts a credit memo that is recorded in the VAT entries. However, neither the cancelled invoice nor the credit memo used to cancel it will be included in the individual VAT record, so the transaction will not be reflected there.

2.	If you want the credit memo to appear in the individual VAT record, use the Create Corrective Credit Memo function. This function cancels the document and ensures the entry is sent to the individual VAT record.


##  🔹 Debit memo - Individual VAT


If you have a debit memo related to your individual VAT record, you need to mark which invoice it refers to. On the purchase invoice, use the Source Invoice No. field to link the debit memo to the related invoice. Click the three dots to open a list of invoices and select the correct one.

<img width="915" height="871" alt="image" src="https://github.com/user-attachments/assets/bd206073-d328-42b7-9109-b20fe994eea7" />


VAT Book Overview for Individual Records.
1.	Invoice that was sent
2.	Debit memo that increases the sent invoice


<img width="959" height="154" alt="image" src="https://github.com/user-attachments/assets/4adb0d5a-bb34-44b7-ab9d-e17bd68b52a1" />


##  🔹	Sending Individual and Summary Records

The sending is done from the VAT Review.

![image](https://github.com/user-attachments/assets/06d3e864-0c0a-4671-922b-78cda7b9e6a7)

For each book, it is necessary to run the VAT overview for a specific period, verify the amounts, and select the action to Send VAT Records.

![image](https://github.com/user-attachments/assets/02bc406b-c08a-4a56-9dc1-3c3d7c751546)


##  🔹	ID of Individual and Summary Records

After the records are submitted, each submitted record receives its unique record identifier on the portal, which is visible in the VAT entries.

Image from the E-Invoice Portal

![image](https://github.com/user-attachments/assets/6537bff4-79f8-4df7-8987-009e1e61db77)

VAT Entries – Single

![image](https://github.com/user-attachments/assets/c2646807-b9fa-4b57-abae-6c4400ec2bbf)

VAT Entries – Summary

![image](https://github.com/user-attachments/assets/3af9cb42-a626-4d03-9526-15b121d6ef74)

The ID can also be viewed from the VAT books. By clicking on the amount in the row, you will access the VAT overview.

![image](https://github.com/user-attachments/assets/755da902-7348-466b-bad5-359fa7208945)

![image](https://github.com/user-attachments/assets/d7098d02-d1ac-4293-a742-6b419bb018b1)


##  🔹	Cancel VAT Records

If we wish to cancel a VAT item that was sent through individual or summary records, the cancellation is performed from the VAT Items list. In the VAT Items list, in the "ID" column for individual and summary VAT records, the ID generated from the e-Invoice portal is entered. This field provides information about which items were sent via individual and summary records. To perform the cancellation, it is necessary to first select one or more rows. After selection, by clicking on the Cancel VAT Record option (either individual or summary), the ID field will be cleared. The ID will no longer be present.

![image](https://github.com/user-attachments/assets/d23a2645-86e4-4a9a-8a21-7b177d69797b)


![image](https://github.com/user-attachments/assets/ca5d7773-8d87-4ada-9033-d8086dd12aa1)


##  🔹	Assign ID to VAT Ledger Entries

When you perform a manual entry on the E Fakture porta - whether it involves individual, summary, or previous tax credit records - the ID will not be automatically transferred to the VAT entries. To address this, a dedicated feature has been developed Set Single, Summary or Previous VAT ID which enables manual entry of the ID directly onto the VAT entries.

![image](https://github.com/user-attachments/assets/4b528c47-9210-488d-8fd5-187616f0cbd8)

 
Upon initiating the action, a page will be displayed where the required ID (individual, summary or Previous VAT ID) may be entered based on either the Entry No. or the Document No.

![image](https://github.com/user-attachments/assets/706256ef-47c5-4fc7-996f-ab15748d8ea7)


![image](https://github.com/user-attachments/assets/c94cd352-1059-43f6-8145-876d81a3eecc)


# 🔶 Electronic records of previous VAT

To the Previous VAT Record (EEPP), new VAT books are created according to the groups and columns listed below. Before sending the EEPP, it is necessary to configure the appropriate URL addresses:

•	Send Previous Tax Rec. Path record DEMO: https://demoppppdv.mfin.gov.rs/

•	Previous Tax Rec. Base URL PRODUCTION: https://ppppdv.mfin.gov.rs/

•	Send Previous Tax Rec. Path: api/v1/public-api/vat-deduction-record

![image](https://github.com/user-attachments/assets/2c8dd971-b1d2-4bf5-9136-caf232d4da14)


![image](https://github.com/user-attachments/assets/bc39d708-2229-4885-a1a4-f21707143f0d)


##  🔹 VAT Books - previous VAT

When creating new books, in addition to the Code and Description, it is necessary to enter the Tag Name and the VAT Record Type. Below is the table for the configuration.

![image](https://github.com/user-attachments/assets/f99cbc71-ebfd-4ef8-9a9e-d060feab7f23)


##  🔹 	Column Name Setup - previous VAT

![image](https://github.com/user-attachments/assets/3fb3729c-5cad-445f-b20d-12484c2350c0)

The following text outlines which columns should be filled with the tag for each book.

![image](https://github.com/user-attachments/assets/33cbe070-be03-41f7-b0e5-5f8e20b90950)

##  🔹	VAT Book Group - previous VAT

It is necessary to add the tag name prescribed by the technical documentation to this record. The following text lists each VAT book group for each VAT book.

![image](https://github.com/user-attachments/assets/b4b40b4b-2486-49ee-b94e-73b65dd99c00)

![image](https://github.com/user-attachments/assets/2bb4bc37-1d69-4c6d-9a3e-32f585ed2fa4)

##  🔹	Send previous Vat records

To send this record, a command Send Previous VAT Record has been added. By clicking on this option, a new page opens where you need to enter the date range, the VAT period option, and if necessary, check the option to create only the file (JSON). If the file is not exported, by clicking OK, the record is sent directly to SEF via the API service.

![image](https://github.com/user-attachments/assets/f8258a35-16cb-4ee3-8e65-b7df4c276c3d)

The date filter is mandatory, as well as approving the period as shown in the image.

![image](https://github.com/user-attachments/assets/c621fc35-d0ad-49cb-be41-33c92bf453ed)

It is possible to export the file by checking the checkbox, and by clicking OK, the file will be exported.

##  🔹 Sent VAT Entries 

After the records are submitted, each submitted record receives its unique record identifier on the portal, which is visible in the VAT entries.

![image](https://github.com/user-attachments/assets/9cf402d2-dc4f-45ab-9cbc-ba6e45c1bda2)


















