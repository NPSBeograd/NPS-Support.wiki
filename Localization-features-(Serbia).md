**Welcome to Microsoft Dynamics 365 Business Central**

Microsoft Dynamics 365 Business Central (BC) is the successor to Microsoft Dynamics NAV (NAV). Base code (this is the layer of which is shipped from Microsoft) is the same for both products. The difference is how customization is handled. As NAV partner we made changes directly to the Base code and ship in a database to our clients. Each new update for Microsoft is a painful upgrade process. BC handles added code in a different way with a focus to be fully upgrade-able each time. It comes with a lot of limitations. It's a challenge both for Microsoft and partners to overcome those limitations and will eventually put aside the painful upgrade process.


On top of the Base Code, we have delivered different extensions. It covers application translations and functionalities that are useful when using Business Central. Help for additional features is described separately.

# 🔶 Overview

## 🔹 How to import Localization package


https://github.com/user-attachments/assets/2ff7fb49-b2ac-4e91-9239-7184e29d5cf9


To become acquainted with our Localization, you should perform a package import. This will allow you to receive specific data based on the package you choose to import. For importing a package for Localization, you can choose from three types of packages, depending on your company's needs. Further details are elaborated in the subsequent text.

_**NOTE:** To avoid replacing your settings within your production environment, it is advisable to use an empty environment or sandbox for package imports. This precautionary measure is due to the fact that the imported package contains data that could potentially substitute your own data and configurations._

The process of importing a package is straightforward and involves just a few simple steps. You can import the package using the function accessible through a search in the assisted setup. The instructions below will guide you through the essential steps.

1. When you're on the Assisted Setup page, select the package.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-99bf435c-2679-4b39-8974-f2d1597323ad.png)

2. Accept warning and next.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-c8fd4582-5b4f-47d3-961c-d52f883c969d.png)

3. Select type of data (Setup Date Only, Complete Sample Data), and next.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-cb9aadb5-6da2-4d95-83aa-4bb74f3e9a8d.png)

**Setup Date Only** - It only includes data with the settings. By choosing this package, you can perform service and expense postings. It includes batch number series and a chart of accounts. You will need to manually create customer and vendor card within your BC. 

**Sample Data** -  It includes data with the settings and data ready for posting (number series, created customers cards, vendor cards, items, fixed asset, chart of accounts, VAT, etc...)

**Complete Sample Data** - It includes data with the settings and data for created customers cards, vendor cards, item, fixed asset, chart of accounts, VAT, posted inventory and documents. Within the General Ledger, you will find recorded transactions, as this package contains them.

4. Download package

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-39c24a17-229f-40c4-b661-365b200610f2.png)

5. It asks the question only the first time you download the package. - Allow Always

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5f6964cc-f8f4-434a-9d0a-c3ded80f5384.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-05146bf9-092e-4479-b226-cebd47b2d93e.png)

6. Apply Package and next.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-d7805bfe-1787-4f4b-977e-3c3dbfc3b7dd.png)


7. Finish

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-90be332f-16db-4e25-beae-2000ef4c2d6f.png)

The package will be ready in a matter of minutes, allowing you to resume your work in Business Central.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a3e9056b-d8bf-4c12-af1b-4574a1d9878d.png)

When you've finished following all the steps to import the package, an additional tuning is required under **Company Information → User Experience → Premium**, as shown in the image. Enter Company Information into the search.

**Premium** - Shows all actions and fields for all business functionality, including Manufacturing and Service Management.

## 🔹 NBS - NBS web service integration

This extension provides connection to National bank of Serbia service, in purpose of downloading and updating the following information:

_1. Partners data (customers and vendors)_

_2. NBS currency exchange list_

_3. Local banks list_

_4. Industrial activities_

_5. Territory regions/countries_

_6. Customer/vendor bank accounts update_


|  Feature| Description | Release |
|--|--|--|
| [Service setup](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-service-setup) | The first steps of adjustment are explained below  |  |
| [How to use](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-how-to-use) | In further steps, you will be instructed how to use and adjust it |  |
| [Import data from NBS](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-import-data-from-nbs) | Fast way to enter data |  |

## 🔹 NBS IPS QR Code

As part of the enhancement of the NBS IPS QR Code and its integration with the National Bank of Serbia, it is now possible to generate an IPS QR Code on outgoing documents. The QR Code contains all relevant payment information, such as the recipient's account number, amount, model code, and reference number. By scanning the code with a mobile banking application, the required payment fields are automatically populated, which speeds up and simplifies the payment process.

The QR code is available on the following documents:
• Posted Sales Invoice
• Posted Sales Invoices 
• Posted Service Invoice
• Posted Service Invoices

The setup is done on the Service Connections page → NBS Setup.

![image](https://github.com/user-attachments/assets/699d1b99-d95d-49b9-bfeb-edc0bb86d531)

When retrieving the URL, the fields for the NBS IPS QR Code will be populated automatically.

![image](https://github.com/user-attachments/assets/ead3ee03-4c76-4e06-b730-bfdeb6dae54a)

The recipient’s name, city, and address are retrieved from the Company Information page and are automatically included in the QR code. The maximum allowed length for this data is 70 characters — if exceeded, only the first 70 characters will be shown.

The current account number is taken from the posted document – specifically, the Company Bank Account Code. If not specified, the account number from the Company Information page will be used.

The payment purpose is always the posted document number.

The payment code is determined based on the VAT Registration No:

1. If the recipient has a VAT Registration No → code is 221

2. If the recipient does not have a VAT Registration No → code is 289

The model and reference number fields are optional:

1. If the model is 97, the reference number must be calculated according to the model 97 algorithm.

2. If the document has model 97 but the reference number is not compliant, the reference number field will be left blank in the electronic banking application.

3. If the reference number is defined without model 97, it will always be transferred to the electronic payment application.

Note: Service invoices do not contain a reference number, which is explained in the following section of the manual (Electronic Payment Operations).

![image](https://github.com/user-attachments/assets/74e5f9ac-6347-4cd4-85b8-a93289c92512)

![image](https://github.com/user-attachments/assets/e99904a2-6c05-462f-bb9c-491dfb5adb98)

![image](https://github.com/user-attachments/assets/63b016a8-0895-4bfe-b06a-b4c9430a299f)


## 🔹 EPE - Banking and Electronic Payment

This functionality is created to help in keeping records of transactions of electronic payments, cash balance and bank account balances. 

|  Feature| Description | Release |
|--|--|--|
| [Set up bank accounts](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-set-up-bank-accounts) | This functionality requires the creation of a No. Series |
| [Payments suggestions](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-payment-suggestions) |  This functionality calls for vendor or employees open entries to make payment suggestions and import payment journal lines|  |
| [Payment import and export files](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-payment-import-and-export-files) | It is set up to export payment journal lines through the file that is further imported throughout banking application; the same programming serves to import bank statement file in program and post payments and withdrawals |  |
| [Sales & Receivables Setup ](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-sales--receivables-setup) | The standard code for the reference credit formula will be defined there|

## 🔹 INS - Instalment on Sales and Purchase

This functionality has been developed as a result of the need for document archiving with different dates of arrival.
 **How to set up Instalment:** 
Setting changes are performed in the Payment Terms table. In search type Payment Terms. A new term of payment needs to be created, enter the code in the tab and select in the field Type -Installments. 
After which a new Action called Installment calculator is initiated, in which you populate the number of installments and period length. In the field length of the period enter duration of periods. For example: one month - 1M, one year - 1Y, needs to be entered.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/9cd97bd8-6fc4-4851-a38b-1d2c61c5f5b2)
![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/0f35c2a4-9009-4a81-8882-4e90f57bc4b4)
![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/aef9f235-8cd3-4028-8acd-ca9e528ac567)

 **How to use Instalments:** 

This functionality is used in the same manner for both sale and purchase.
After entering all the necessary data, in the header and lines of the document in the Invoicing tab, you need to select the code for the payment terms code that we have created earlier. If is necessary you can change the number of installments, level of installments or the due date in the document by clicking on the statistic; in the Installments tab it is possible to make any required changes before posting document. After posting, the same number of customer-vendor entries is being created as per the number of installments, with different due dates.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/281be75a-8045-4509-adb3-ea5eacba119a)
![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/c818e670-f76b-410d-a6f1-1d1d2f4d3512)

## 🔹 CCV - Contact Customer Vendor same No

**This** functionality was developed due to the need that when creating a Customer/Vendor from a contact card (existing or newly created), the number series does not increase, that is, that the same number series is used for both the contact and the Customer/Vendor created from that contact, and vice versa, when a Customer/Vendor has created first, the Contact will be created automatically (or through processing Create contacts and will have the same number series as the previously created Customer/Vendor. This refinement enables the need to record the relationship with one business partner as a Customer/Vendor, and also enables an overview of the Balance (outstanding liabilities) of the Customer as a Vendor and vice versa.

**Setup**

New Vendors can be created in two ways: 
- [From the Contact table.](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-creating-a-vendor-from-a-contact-card) 
- [Directly from the Vendor table.](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-create-contacts-from-vendors) 

New Customers can be created in two ways: 
- [From the Contact table.](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-creating-a-customer-from-a-contact-card) 
- [Directly from the Customers table.](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-create-contacts-from-customers) 

When entering a contact, it is possible to enter additional information, e.g. economic sector of business, type of business relationship, mail groups, addresses. If the Customer/Vendor is created from the contact card, all data that already exists on the contact will be transferred to the Customer/Vendor card, and vice versa, if the contact is created from the Customer/Vendor card, all data that exists on the Customer/Vendor will be transferred to the contact. 

In order to be able to create a new vendor/customer/contact same No, it is necessary to enter the keyword _**Marketing settings**_ in the quick search, then on **_the Numbering tab_** mark the fields **Vendor same No.** and **Customer same No**. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-9156270c-738b-4dd1-9022-98d0355a5ebc.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-925d2e86-50be-4e0e-9525-0821d4efe20d.png)

It is necessary to set the number series in the field **Vendor Nos**. This is done from the Purchases & Payables Setup page.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-53feeeb1-f2b1-4b0b-ae5a-427fdfba4470.png)

It is necessary to set the number series in the field **Customer Nos**. This is done from the Sales & Receivables Setup page.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e218078b-9de6-416e-b0a0-eec07d6f5d99.png)

## 🔹 PRA - Payables Receivables Accounts

The functionality will not allow apply entries two different posting groups.
- The Customer Posting Group is added to Detailed  Customer Ledger Entries.
- The Vendor Posting Group is added to Detailed Vendor Ledger Entries.
 
![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-c20a2b49-6e23-4470-83b5-cdeb722ec110.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-75e22e65-f911-4878-a3bd-12487a26390a.png)
 
Filtering by posting group is enabled on the following reports:

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-7895283d-a498-45bd-924a-0b50c60c2af2.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a4ac3fa5-1b98-469b-96ec-b8f0efab5d37.png)


## 🔹 PHI - Physical inventory posting

This functionality secures possibility to check for inventories on hand and compare them with real inventories count, with the purpose of posting discovered surplus or shortage.

Also, it provides possibility to reclassify items, regarding changing items dimension, location code, serial no., lot no. or variant.

**In this section:**

|  **Feature**|  **Description**|  **Release**|
|--|--|--|
|[Physical inventory orders](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-physical-inventory-order)|Inventories can be counted multiple times for one order/location, for example when item groups need to be assigned to different employees.||
| [Item reclassification](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-items-reclassification-journals) | Items reclassification, change of dimensions, tracking codes, variants or location codes |  |
| [Physical inventory posting](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-physical-inventory-posting-1) | Physical inventories calculation and comparison to items on hand, posting of surpluses or shortages |  |


## 🔹 DPO - Document-Printout

Every company needs efficient tools to keep track on its assets and obligations and have simple and fast ways to gain those information.

Our reporting functionality provides you with such tools and simplifies your everyday analyzing processes.

**In this section:**
| Feature                       | Description | Differences from standard reports |
|-------------------------------|-------------|-----------------------------------|
|[Sales - Quote](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-sales-quote)|   |   |
|[Sales - Invoice](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-service-invoice)|   |     | 
|[Sales - Credit Memo](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-sales-credit-memo)| |
|[Sales - Shipment](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-sales-shipment)|   |   |
|[Sales Pro Forma Invoice](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-sales-pro-forma-invoice)|   |   |
|[Purchase - Credit Memo](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-purchase-credit-memo)|   |   |
|[Purchase - Receipt](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-purchase-receipt)| | |
|[Service - Invoice](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-service-invoice)|  |  |                                                                                                       
|[Service - Credit Memo](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-service-credit-memo)|   |   |
|[Service - Shipment](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-service-shipment)| | |
|[Warehouse Posted Shipment](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-warehouse-posted-shipment)|   |   |
|[Warehouse Posted Receipt](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-warehouse-posted-receipt)|   |   |
|[Internal Invoice](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-internal-invoice)|   |   

**Set up NPS Report**

A wizard **NPS Report Selection Setup Wizard** has been created that asks if the user wants to use localization reports or standard documents.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/41e93695-b6e7-4311-b482-8c281cf2e6f4)

After you accept warning and privacy notice you are able to step forward on selecting the right package for you. 

There are three options: 
- **_Empty_**, 
- _**Standard Report**_ - use standard document prints, 
- _**Localization Report**_ - use localization document prints

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/f879e376-0afc-46e9-bda6-24ef00a030f6)

After you select desired package data click on _Download_ package first, then after it is downloaded check _Apply Package_ option and then you are ready to proceed forward, click Next.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/f96c78bf-8f6f-4f7c-b5c7-e0ff79a4fcf4)


That's it! You have required data. Depending on what the user chooses in the background, the corresponding package will be imported automatically. After you click Finish the package will be applied to your company.

Substitute Document Report
The following standard reports have been replaced in the _**Localization Report**_ package:

| Standard Report ID | Standard Report Name | New Report ID | New Report Name|
|--------------------|----------------------|---------------|----------------|
| 1304  | Standard Sales - Quote          |   49021061     | NPS Standard Sales - Quote|
| 1306  | Standard Sales - Invoice      |  49021041      | NPS Standard Sales - Invoice|
| 1307  | Standard Sales - Credit Memo   |   49021046     | NPS Sales - Credit Memo     |
| 208  | Sales - Shipment          |   49021045     | NPS Sales - Shipment|
| 1302  | Standard Sales - Pro Forma Inv          |   49021053     | NPS Sales - Pro Forma Invoice|
| 407  | Purchase - Credit Memo      |  49021054      | NPS Purchase - Credit Memo|
| 408  | Purchase - Receipt        |  49021050      | NPS Purchase - Receipt |
| 5911  | Service - Invoice          |   49021048     | NPS Service - Invoice|
| 5912  | Service - Credit Memo               |   49021055     | NPS Service - Credit Memo     |
| 5913  | Service - Shipment      |  49021056      | NPS Service - Shipment|
| 7309  | Whse. - Posted Shipment    |  49021049      | NPS Whse. - Posted Shipment  |
| 7308  | Whse. - Posted Receipt               |   49021059     | NPS Whse. - Posted Receipt     |
| 5704| Transfer Shipment               |   49021086     | NPS Transfer Shipment     |
| 5705| Transfer Receipt      |  49021087      | NPS Transfer Receipt|
| 5875| Phys. Invt. Order Diff. List    |  49021070      | NPS Phys. Invt. Ord. Diff. Ls.  |
| 5878| Phys. Invt. Recording               |   49021065     | NPS Phys. Invt. Recording     |

## 🔹 REP - Reporting

Every company needs efficient tools to keep track on its assets and obligations and have simple and fast ways to gain those information.

Our reporting functionality provides you with such tools and simplifies your everyday analyzing processes. 

**In this section:**
| Feature                                  | Description | Differences from standard reports |
|------------------------------------------|-------------|-----------------------------------|
| [Customer - IOP](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-customer-iop)  |Customer - IOP is a report that shows customer's invoices that are partially paid or not paid.||        |           |         |
| [Vendor - IOP](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-vendor-iop)   |Vendor - IOP is a report that shows vendor's invoices that are partially paid or not paid.|        |           |         |
|[Purchase Price Calculation](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-purchase-price-calculation)|The purchase calculation shows the item charge costs associated with that receipt as well as the unit cost.||
|[NPS Inventory - Transaction Detail](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-nps-inventory-transaction-detail)|This report shows the value and quantity changes in the condition of items by locations and document numbers.| Added columns |
|[Stock List](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-stock-list)|Stock list is a report that shows the availability of items by location in the quantity expressed in their units of measure.||
| [NPS Customer - Detail Trial Balance](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-nps-customer-trial-balance) | This report enlists all transactions by document type and date, providing possibility to check and analyse amounts in both local and foreign currencies.         | Customer posting group filter      |
|[NPS Customer - Summary Aging Simp](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-nps-customer-summary-aging-simp)|This report shows the amounts due by period, for the selected customer during the selected period.| Customer posting group filter, extended customers balances due up to over 360 days|
| [NPS Customer - Sales list](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-nps-customer-sales-list)           | Valuable report when it comes to getting fast information about sales in one place.| Customer posting group filter|
|[NPS Customer Balance to Date](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-nps-customer-balance-to-date)|This report helps to inquire information about balance per customer on the specific date. It shows all customers that have open balance.| Customer posting group filter|
| [NPS Customer - Trial Balance](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-nps-customer-trial-balance)        |  It shows changes in receivables balances over a certain time period, both on credit and debit side, with possibility to filter by customer posting groups.         |     Customer posting group filter    |
|[NPS Vendor - Balance to Date](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-nps-vendor-balance-to-date)|This report helps to inquire information about balance per vendor on the specific date. It shows all vendors that have open balance.| Vendor posting group filter|
| [NPS Vendor - Detail Trial Balance](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-nps-vendor-detail-trial-balance)   |This report enlists all transactions by document type and date, with possibility to check amounts in two currencies.| Vendor posting group filter|
| [NPS Vendor - Purchase List](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-nps-vendor-purchase-list)          |   The report pays attention to all the purchases within a certain time period          |Vendor posting group filter  |
|[NPS Vendor - Trial Balance](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-nps-vendor-trial-balance)|This report helps to inquire information about balance per vendor on the specific date. It shows all vendors that have open balance.| Vendor posting group filter|
|[NPS Vendor - Summary Aging Simp](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-nps-vendor-summary-aging-simp)|This report shows the amounts due by period, for the selected vendor during the selected period.| Vendor posting group filter, extended vendors balances due up to over 360 days |
|[NPS Trial Balance With Start Balance](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-nps-trial-balance-with-start-balance)|This report shows Credit and Debit Balance, Net Charge and Net Charge Balance for each G/L Account, group and class of G/L Accounts on the specific date. |Added options and columns|
|[Vendor - Detail Trial Bal. in Curr. and LVT](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-vendor-detail-trial-bal-in-curr-and-lvt)|This report enlists all transactions by document type and date, providing possibility to check and analyse amounts in both local and foreign currencies. ||
|[Customer - Detail Trial Bal. in Curr. and LVT](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-detail-trial-bal-in-curr-and-lvt)|This report enlists all transactions by document type and date, providing possibility to check and analyse amounts in both local and foreign currencies. ||
|[Commitment Analysis Summary](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-commitent-analysis-summary)| This report shows the analysis of Customers, Vendors, Bank Accounts, Employees, Fixed Assets distributed by G/L accounts. The report presents the following data: starting balance, debit amount, credit amount, not due and overdue amounts.||
|[Commitment Analysis](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-commitent-analysis)| This report shows the analysis of Customers, Vendors, Bank Accounts, Employees, Fixed Assets distributed by G/L accounts. The report presents the following data: debit amount, credit amount, remaining amount and balance by document numbers.||

## 🔹 FAM - Fixed Assets Management

The following topics provide more information on how to use Fixed asset advanced functionality, to post, change and analyse detailed data on fixed assets through Business central.

**In this section:**

|  Feature|Description  | Release |
|--|--|--|
| [FA history](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-fa-history)| Information on changes regarding tracking assignment/discharge of fixed assets by location, employee or customer. It also provides valuable report for review or print out and verification|  |
| [FA preparation posting type](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-fa-preparation-posting-type)| It serves to companies needs to keep track on fixed assets that are purchased but not yet in use |  |
| [FA details](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-fa-details)|Detailed information source on fixed assets posted transactions and changes  |  |
|[Set up depreciation on FA classes and subclasses](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-set-depreciation-on-fa-classes-and-subclasses)|It makes it easier to fill in all necessary information regarding depreciation by only choosing the right class/subclass, instead of filling out each FA detail card separately|

## 🔹 NIA - Negative Inventory Adjustment Allowance

Negative Inventory Adjustment Allowance

NIA provides that any negative Item Quantity can not be posted on posting date, except in case if on Item Card is set differently (Option “No” on Prevent Negative Inventory on Inventory Tab). This practically means that if a certain Item is on stock today but yesterday was not, the program shows an error when you try to post on that date when that Item was not on stock.

 Inventory Setup

Before posting any Item Ledger Entries there should be a setup which defines how to control negative inventory posting.
1.	Open Inventory Setup.
2.	Set field Prevent Negative Inventory on General Tab to enable standard functionality to prevent negative inventory. 

 Item Card 
1.	Open Item Card.
2.	Choose Prevent Negative Inventory on Inventory Tab from options:
-	Default (Yes): option is used if you want always to prevent negative posting on the Item.
-	Yes: option is used if you want always to prevent negative posting on the Item.
-	No: option is used if you don't want to prevent negative posting on the Item.

 Post Sales Order

Sales Order is used to post items to customers. When posting Sales Order program checks if there is any inventory for Item, on a certain location and on posting date.
1.	Open Sales Order and create a new document.
2.	Enter Customer No. and all other mandatory data.
3.	Choose Item No. 
4.	Choose Location Code and other mandatory data
5.	Post Sales Order by choosing Posting->Post

The program shows error and prevents the negative posting of Item on Location in case there is no Inventory on Location on specified posting date.

 Post Sales Invoice

Sales Invoice is used to post items to customers. When posting Sales Invoice program checks if there is any inventory for Item and on a certain location on specified posting date.
1.	Open the Sales Invoice and create a new document.
2.	Enter Customer No. and all other mandatory data.
3.	Choose Item No.
4.	Choose Location Code
5.	Post Sales Invoice by choosing Posting->Post.

The program shows error and prevents the negative posting of Item on Location in case there is no Inventory on Location on specified posting date.

 Post Item Journal

Item Journal is used to post items to and from locations. When posting Item Journal program checks if there is any inventory for Item and on a certain location on posting date.
1.	Open Item Journal and create a new line.
2. Enter Document No.
3.	Choose Item No. 
4.	Choose Entry Type Negative Adjmt. or Sale.
5.	Choose Location Code 
6.	Post Journal by choosing Actions->Posting->Post.

The program shows error and prevents the negative posting of Item on Location in case there is no Inventory on Location on specified posting date.

## 🔹 DCA - Debit Credit Amounts

This functionality provides users with an easy way to change the posting side of transactions, which is particularly useful in situations where corrections or adjustments need to be made to customer, vendor, bank, or FA accounts. It allows for quick and efficient updates to the debit and credit sides without the need for manually deleting and re-entering data.

This option is very useful in daily operations as it allows you to change the posting sides in just a few steps, saving time and reducing the risk of errors in the process.

|  Feature|Description  | Release |
|--|--|--|
| [Change debit credit side](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-change-debit-credit-side)|This functionality allows you to change posting side of transactions.|  |
| [Red reversal posting](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-red-reversal-posting)| Sometimes a user wants to undo a shipment or a receipt. In these situations, it is recommended to perform the undo as a red reversal posting, which creates a transaction with the opposite sign on the same side.|  |
| [One-side posting](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-one-side-posting)|For certain accounts, it is possible to set the posting to only one side, such as a credit amount. This setting is made on the G/L Account Card.|  |


## 🔹 COM - Compensation

This functionality is created for planning, contracting and posting obligations fall due by compensating Customers and Vendors, creating related document called _Compensation proposal_.

Pre-requisites for using this functionality is to set contacts relations between linked Customers and Vendors, which are business partners a company has payables and receivables at the same time. 

There are fields, _Balance(DVT) as a vendor_ and _Balance(DVT) as a customer_ on vendors and customers contact cards. According to these amounts, the system recognizes total amount of payables/receivables with certain partner and can create Compensation proposal.

 **How to create Compensation overview:**

Before Compensation proposal is created, you can find Vendors and Customers that have condition for compensation and look for the amount for compensation. This can be done through report called _Customer/Vendor preview_, with possibility to filter Customer/Vendor.
1.	Go to Search window and type Customer/Vendor preview
2.	Select No. of contact from Filter-Contact list, if you want overview balances for one or a few partners. 
3.	You can Filter totals by Date filter, Salesperson filter, Sales cycle filter etc.

|**No**.| **Name** |**Cust.balance**  |**Vend.balance**  |**Difference**  | **Possible compensation amount** |
|--|--|--|--|--|--|
|  C0050| Dynamic trade doo | 12000 | 22000 | -10000 | 12000 |

 **How to create _Compensation proposal_:**

With the list of partners eligible for compensation, next step is to create Compensation proposal. Compensation proposal can be printed as a separate report to send to business partner for confirmation.
1.	Go to _Payment journal – Process – Suggest compensations_. New page will open, it is necessary to set up fields for Posting date, Document number and Description. It is possible to select certain Vendor/Customer, simply enter Ven./Cust. No.
2.	Depending on open entries for all or a few Vendors/Customers and payables/receivables due date, the system will create journal lines. You can arrange the journal, having some lines deleted, if not desired to make a compensation for all the payment journal lines.
3.	You can check Applies to doc. No. and Applies to doc. Due date. These fields are editable, in case you want to choose a different invoice to apply.
4.	Correct amounts to be applied are related to open Customer/Vendor entries. Payment journal balance is to be 0.
5. Then go to _Report – Compensation proposal_ to print the report in order to forward it to your business partner for confirmation. 

**How to post compensation:**

If your business partner confirms, the final step is to post compensation journal lines from Payment journal.

New Customer/Vendor entries will occur after Payment journal is posted. As a result, original invoices are applied, having payables and receivables settled.

## 🔹 VAT - VAT Management

VAT is a general consumption tax that is calculated and paid. The Vat in RS is 10% (general percentage) and 20% (special percentage). VAT is calculated for all taxpayers. It is calculated once in a month or once every three months. When VAT will be calculated depends on which category you are. After you finish the VAT calculation, you need to send it to the tax administration. The tax administration controls your VAT, because you will send it.

What is VAT in Business Central and how can we calculate it easily and precisely? It is the right time to find out.

For your VAT calculation to be easier to work with, you should define VAT Identifiers. The VAT Identifiers will be set on VAT Posting Setup. Documents entered and documents created in Business Central will have appropriate VAT identifiers. The VAT Identifiers will help you to define the VAT Book. All VAT books together are a VAT calculation.

| **Feature**| **Description**| **Release**| 
|--|--|--|
| [VAT book groups](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-vat-book-groups) | Define the lines of a VAT reporting form| |
| [VAT identifiers](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-vat-identifiers) | Describes the posting of VAT Identifier when posting VAT entries for a certain combination of   Posting Group | |
| [ Postponed VAT](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-postponed-vat-in-sales-and-procurement)| VAT amount is to be suspended as it is not possible to settle it at a given time. .||
| [Reverse Charge VAT](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-reverse-charge-vat) | It is calculated on some services from abroad. | |

## 🔹 RVE - Reverse

With this functionality, companies can use specific document called _Reverse order_, to assign any item to employees, customers or vendors. 

It goes with an option for print out shipments and receipts of reverse transfers and also with possibility to check reverse assignment review showing active reverse orders for certain period.

**In this section:**
|Feature  | Description | Release |
|--|--|--|
| [Reverse orders](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-reverse-orders) |  Offers possibility for posting and efficient tracking items assigned to either employees, customers or vendors|  |
|  [Undo Shipment](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-undo-shipment)| Reverses a posted shipment, restoring items to the original location |  |
|  [Inventory reverse preview](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-inventory-reverse-preview)| It is a report that provides valuable information on when/to whom are items given for use |  |

## 🔹 MNM - Minor assets management

Minor assets allows the transfer into use after purchasing of minor assets. When put into use, it can then be issued in reverse. To perform entries for minor inventory in use, it's necessary to set up Item Journal Template. Create a new form, and on that form, you will define:

1. No. Series
2. Source Code
3. Subtype

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/4e462605-6b5b-4610-bf78-7584c181cafe)

The next step is to set up the Batches.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/aea732eb-728c-4e91-8a43-ce768927080a)

Adjust the General Posting Group and Location Code for Minor Assets in the Item Journal Batches, and finally, enter the Subtype at the bottom of the table.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/2fb90bbf-8a22-496b-8b60-49d65376ea68)

General Posting Setup.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/da004fc2-7640-439f-9ed6-c74eb05d0539)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/4fa57f81-0e69-48d4-9d66-3b610bd8a3be)

When you want to transfer minor assets into use, this is done through the Item Journal.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/9d03c869-67d5-4b83-8fb5-fdf2bef43db8)

Select the created template from the list, as shown in the picture.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/611feec1-2a23-4bd3-b584-383c43894763)

In the Item Journal, Enter Type - Negative Adjustment is entered, and Item No, Location Code, and Quantity are entered.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/9c77cd60-0552-4c1f-b3a3-47fd75be6976)

Item Ledger Entries Preview.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/83d1a7a4-04ae-4da0-bf25-0018369c0b16)


## 🔹 DPS - Double Posting

This functionality is developed for posting transactions of class 9 – calculation of manufacturing cost of goods sold. 

It is possible to enter these changes through Double posting settings on Account card using two different ways: 

- [ ] Direct double posting
 on account
- [ ] Double posting through dimension group values 

**In this section:**

| Feature | Description |  Release|
|--|--|--|
| [Direct double posting on account](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-direct-double-posting-on-account) |  This setting is used in case we want to directly post and create two additional class 9 entries, with each transaction posting, for the accounts pre-defined to have this ability|  |
|  [Double posting through dimension group values](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-double-posting-through-dimension-group-values)| Functionality used if needed to set and post double-posting transactions through group dimension values |  |

## 🔹 AXR - Advanced Exchange Rates

Within this functionality, users are allowed to select a separate account for each posting group of customers/vendors, on which the realized and unrealized exchange rate differences will be posted. The need for this functionality arose from the accounting regulations which require that exchange rate differences from relations with Parent, Dependant and related legal entities be recorded in different accounts (about to accounts set in currencies). 

An additional advantage that the processing includes is that the general ledger items resulting from the processing of exchange rate differences are recorded by the number of sources (number of customers/vendors). 

Before working with this functionality, it is necessary to enter the NBS exchange rate on the day when the processing is done:
1. In quick search find Currencies
2. Select the currency for which you want to enter the exchange rate
3. Choose Process->Exch. Rates and enter the currency

 Adjust Exchange Rates Setup

1.	In a quick search, type Adjust Exchange Rates Setup
3.    Choose New to add a new line
2.	Enter posting groups, currency and corresponding accounts of realized / unrealized, gains/losses exchange rate differences

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-0c0b7a11-252b-4066-ab9a-20c0f2787e1f.png)


Lines on this list can be edited or deleted with the appropriate actions.
Based on these settings when processing exchange rate, these combinations will be posted to the corresponding accounts.

After these settings, the Adjust Exchange Rates functionality can be started:

1. In a quick search, type Adjust Exchange Rates
2. Enter Starting/Ending Date for which exchange rate differences are to be calculated.
3. Enter other related data 
4. Click OK to start the calculation and posting 

## 🔹 PGI - Inventory (Journal) Posting Groups
**Items General business posting groups**

This functionality allows to set gen. bus. posting group on locations that will copy to all item journal lines.
 
It can be done for different actions with items – transfer, assembly order, physical inventory, opening balance, revaluation, reclassification. 

 **I How to set gen. bus. posting group on Item journal batch**

This functionality regarding inventories enhancements allows to set up gen. bus. posting groups on _Item journal batches_ that will apply to all item journal lines.

1.	Find Item journal templates in Quick search engine
2.	Choose template for adjustments and on Navigate tab, select _Journal batches_
3.	Choose _Gen. bus. posting group_ on Item journal batch that will be used as a default value with data in journal lines

 **II Assembly orders**

We use assembly order to create items that are a combination of more items/resources and needed to be sold or placed in location as assembly on stock. 
In order to use this option, it is necessary to create an assembly item and adjust assembly setup. 

 **How to create assembly item:**
1.	Go to items and create a new one. Choose inventory posting group
2.	On Replenishment tab find Assembly section, and choose Assembly BOM – “yes”
3.	New page will open. Add lines with items/resources to form  your assembly item. Here you will define item tracking lines if needed

  **Adjust Assembly setup**
1.	Go to gen. business posting groups and define one for Assembly orders
2.	Find Assembly set up, General tab and on field Gen. bus. posting group select posting group for assembly orders that is previously created
3.	_Numbering tab_ requires attention, meaning to select new no. series Assembly order nos., Posted assembly order nos. There are additional two fields for Assembly quote nos. and Blanket assembly order nos., if needed to use and adjust

Here you will find additional assembly setup options such as:
-	_Stockout warning_: it specifies whether stock availability warning will appear during sales order entry
-	_Default location for orders:_ specifies in which location assembly order are created by default
-	_Copy component dimensions from:_ specifies if dimension is to be copied from item/resource card or Order header

**How to create and post Assembly order for stock**

1.	Find Assembly orders and create New
2.	Choose item assembly and quantity
3.	Enter items in Assembly order lines
4.	Check Posting tab, it should have pre-defined gen. business posting group for Assemblies
5.	Post assembly order. Ledger entries for items/resources spent will show as Assembly consumption entry types, created assembly as Assembly output

**How to create assembly order within the Sales order**

You can create assembly order within Sales order document. Prior to this it is only necessary to have item defined as assembly, as shown in one of the previous sections. 
1.	Open new sales order
2.	Fill in standard General tab fields
3.	In Sales order lines, choose your assembly item and go to column _Quantity to assembly to order_. Fill in with the number of quantity and then on drill down to record, new page will open. On the page, define item/resource lines to compose this assembly order
4.	By posting the sales order, in the background, assembly order is created and posted; to check this, go to posted assembly orders, or check item ledger entries
5.	Item ledger entries will be posted with Assembly gen. bus. Posting group, as defined in Assembly setup

 III **Transfer orders**

Gen. bus. Posting group is to be created for transfer orders. It can be set up on Location card. 
1.	Go to Location. Create In-transit location and setup field Gen. bus. Posting group for “transfers”
2.	Go to Transfer routes and define Transfer routes matrix
3.	Set gen. business group for transfers in items journal batch for this activity

**How to create and post Transfer orders**

1.	Search for transfer orders and create a new order
2.	Set header fields – Transfer from, transfer to location
3.	In-transit code should automatically appear, according to previously adjusted transfer routes
4.	With previous steps, field Gen. bus. Posting group will automatically fill in, since it is modified within the location for transfer
5.	Fill in Transfer order lines, post the shipment and receipt. Two documents will be created: Transfer order shipment and Transfer order receipt
6.	Item ledger entries will be posted with Transfer gen. bus. posting group, as defined in header of the transfer order document

## 🔹 DCT - Document Subtypes

Document subtypes provide possibility to post different types of transactions regardless of current settings on items, customers and vendors. 

If any specific situation requires to set up new posting scheme (specific combination of posting groups and new G/L accounts), it can be achieved through this extension. 

Companies can create document subtype for each business transaction, having at the same time a benefit of classifying transactions, sorting out and further use in internal analyses.

 **How to set up document subtypes:** 

There are Sales document subtypes and Purchase document subtypes. Instructions go for both Purchase and Sales documents, with remarks to eventual differences. 

Go to search and type Sales document subtypes or Purchase document subtypes.

Click on New and set some of the standard fields:
1.	_Document code_ – short code for the document type you want to create
2.	_Document description_ – further details, description on your new document type
3.	_General business posting group_ – in most of the cases it will be more convenient to create new gen. buss. post. group in order to set up new posting scheme
4.	_VAT business posting group_ – create a new one if existing are not eligible to make combination
5.	_Vendor/Customer posting groups_ – this option exists if there is a need to change vendor or customer posting group for the purpose of specific posting scheme
6.	_Payment method_ – used to define payment method for our document type, it can be chosen as type of balance account (G/L account or Bank account)

8.	_Check_ if it is for Internal correction – for Credit memo and Return orders
9.	_Document type_ – it can be a choice between existing document types: offer, order, invoice, credit memo, return order, blanket order. 

This setting will affect on visibility within different document types. For instance, if our document subtype is for sales invoice, it will not be offered for selection in any other sales document.

10.	_Posting number series_ – serves to create new posting no. series for your document type
11.	_Receiving number series_ – if necessary, to define new receiving no. series
12.	_Vendor/Customer name_ – all can be set up only for a certain customer/vendor

**How to use document subtypes**

Document subtypes can be created and used in various transactions such as:
1.	Sales/Purchase return
2.	Sales/Purchase prepayment
3.	Sales return for sales from the previous fiscal year
4.	Debit and credit memo
5.	Payment discounts and sales/purchase discounts
6.	Different expenses, such as gifts given to customers for presentation of products etc

_Note_: 
It is necessary to add relation between new posting no. series and no. series of the standard posting document type. For instance, if we want to create new sales invoice document subtype, and our new no. series is PNS and our standard no. series for sales invoice is PKF, we need to manage relation between those two. 

This can be done through _No. series administration_ – find your standard posting sales invoice no. series – go to _Navigate – Relationships_. Add new no. series code to relate to this standard one. 

| Feature | Description |  Release|
|--|--|--|
| [Purchase document subtype](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-purchase-document-subtype) |  New purchase document subtype for returned goods may require updated VAT settings per specific regulations.|  |
|  [Sales document subtype](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-sales-document-subtype)| New sales doc subtype for testing new machine with used items

## 🔹 PPE - Prepayment

Prepayment functionality enables posting of prepayments and preparing related prepayment documents according to local regulations VAT requirements. 

Therefore, this feature requires and correlates with certain VAT functionality extension options. 

The rule says that Prepayment sales invoice must be posted if prepayment was received from customers and items were not shipped in a period that prepayment was received. 
Respectively, prepayment purchase invoice is received from a vendor in case that company has paid for items that were not received within the same period when the prepayment was.

**In this section:**

|Feature|Description  | Release |
|--|--|--|
|[Sales prepayments](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-sales-prepayments)  | Shows settings and functionality of sales prepayment posting, prepayment invoices and final invoice for items or services 
| [Purchase prepayments](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-purchase-prepayments)| Shows prepayment functionality regarding purchasing activities
|[Prepayment credit memo](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-purchase-prepayment-credit-memo)|Information on how to reverse posted prepayment invoice

## 🔹 ICA - Item Charge Assignment 

 Item Charge Assignment
ICA is used to order certain items, dependent costs allocated according to certain criteria to those items.

The program can save the charge of the articles, e.g. transport or packaging - which can be added to ordered items.

Using this functionality, the cost of product purchase can be directly determined and analyzed.

By adding item charge (dependent purchase costs) to the order, costs can be allocated directly to the items.

 Item Charge Assignment by Tariff Number

If a charge by Tariff number is used, the Tariff number must be defined.
-	In the quick search, type Tariff Numbers and there you can enter the tariff numbers to be used:


|No.|Description  |Rate %  |
|--|--|--|
|0210.19  |Komadi pilećeg mesa  | 1,5 |

-	After defining the tariff numbers, on the Item card enter the appropriate Tariff number for that item on the Cost & Posting tab. 

On order/Invoice:
Add a new shipping cost line for the newly created Order / Invoice.
1.	Select the option Charge (Item) in the field Type.
2.	Select in the field No. some Item charge
3.	Enter 1 in the field Quantity.
4.	Enter the Unit cost as well.
5.    Click the button Line->Related Information->Item Charge Assignment.
Run the Item Charge->Suggest Item Charge Assignment by Tariff Number.

After that, the costs will be distributed among the items. 

After selecting the close button, a window will appear asking "Purchase Line has multiple item charge assignments. Do you want to split line per assigned item charge?" If you select "Yes", the program will split the cost into as many lines as there are items with a tariff no with the corresponding amount, if you select "No" the cost will be in one line with the amount in full. 

 _Breaking of dependent costs by dimensions_
When we have several items with different dimensions on one purchase order/invoice and need to be assigned dependent costs, functionality has been developed that automatically creates separate items for each dimension combination ID when posting dependent cost related to multiple receivers or delivery.

## 🔹 Posting Descriptions

The Posting Description function allows users to define custom text for the description field in ledger entries, improving clarity and traceability of posted transactions.

| Feature | Description | Release |
|--|--|--|
|[Posting Descriptions](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-posting-description)| It is possible to change the posting description so that it is automatically generated in the description field based on the setup |  |

## 🔹 CSD - Cash Desk

Cash Desk operations include taking, keeping and issuing cash. Transactions cash in one company are done through the cash register
. This functionality was developed due to the need to record cash transactions. Cash registers are based on the possibility of posting payment journals. 

| Feature | Description | Release |
|--|--|--|
|[Cash desk settings](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-cash-desk-settings)| Description of important steps to follow for completion of functionality setup |  |
|[Cash Receipt List](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-cash-receipt-list)| It is the process of opening journal in order to make the posting|  |
|[Cash Withdrawal List](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-cash-withdrawal-list)| It is the process of closing journal in order to make the posting|  |
|[Correction Select Lines and Reverse](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-correction-select-lines-and-reverse)| It is the process of correction select lines or cash order reverse |
|[Closed and Post Cash Report](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-closed-and-post-cash-report)| It is the process closed and posting cash report  |

## 🔹 IFR - Item - FA Reclassification

This functionality was developed due to the need to record transactions related to fixed assets and items.
Functionality was developed due to the need to put a certain item into use as fixed asset and that the system maintains the connection of these transactions through adjustment item cost job.

 **How to set up Reclassification:** 
The path is as follows:
1.	Type in search Item FA Reclass. Setup

Setup is done in table Reclass items to FA setup. It`s required to set No. series for documents, as well as posting groups, fixed assets posting type and balance account number for item and fixed asset. After that it’s required to enter source code for Reclass from FA to Item and vice versa.

 **How to use Reclassification:** 

| Feature | Description |
|--|--|
| [Item to FA Reclassification](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-reclass-item-to-fa)|  How to use Item to FA Reclassification |
|  [FA to Item Reclassification](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-reclass-fa-to-item)| How to use FA to Item Reclassification |

## 🔹 DIM - Dimension Management

 Modify dimensions on posted entries
If some dimension on a document has been posted mistakenly, this functionality enables changing posted dimensions on posted entries. 
1.	Go to General Ledger Entries and search entry that should be changed.
2.	Choose Actions->Modify dimensions
3.	Enter the new dimension
4.	Press OK button to apply entered changes

Now on that G/L entry there must be a new dimension which was entered.

_Note: If G/L entry, which is modified, has an account schedule (costumer/vendor entries, Fixed Assets entries, etc), modified  dimension will be registered on that entries automatically._

##  🔹 YEP - Yea-End Process

All No. Series that we have created and that we use for easier tracking of all business changes and processes should be reopened for the next year.

|  **Feature**|  **Description**|  Release |
|--|--|--|
| [Create No. Series Line](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-year-end-process) | When opening a new business year in BC, a new No. Series must be created that will be used for the following year. | 

##  🔹 Bosnia and Herzegovina

Certain features within the Serbian localization are tailored to support regulatory and operational processes relevant to Bosnia and Herzegovina.

|  **Feature**|  **Description**|  Release |
|--|--|--|
| [VAT Records](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-vat-records--bosnia-and-herzegovina)  | The VAT legal regulation for Bosnia and Herzegovina is supported. |  
| [Fiscalization for BIH](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-fiscalization-for-bosnia-and-herzegovina) | Connection with external services for fiscalization in Bosnia and Herzegovina is enabled. |

# 🔶 NBS web service integration

## 🔹 Service setup


https://github.com/user-attachments/assets/5b5ff9cd-bfc6-4601-a7d1-5009ba1d67a3


There are pre-conditions for this extension to be activated.

- Company's membership in National bank of Serbia web system
- Installation of digital certificate

Find from the menu or search for _Setup&Extensions_, _Service connections_/_NBS Setup._

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-0b41cdd3-9882-4269-bd09-65cecee501c3.png)

Click on NBS Setup, then _Setup_.

Enter _NBS user name_, _NBS password_, _NBS licence ID_. The rest will be automatically filled in by clicking on _Set URLs to default_.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b4e15ed0-fcab-417f-8dd6-ee6798749bae.png)

Click on "_Test connection_" action. 

Block customer if bank is blocked – This function enables the system to block a customer whose bank account is under enforced collection by the National Bank of Serbia (NBS). As a result, it will no longer be possible to issue invoices or post payments for that customer.

Block vendor if bank is blocked – This function enables the system to block a vendor whose bank account is under enforced collection by the NBS. Consequently, posting purchase invoices and making payments to that vendor will be disabled.

**Note:** Blocking can be removed if you wish to continue cooperation with a blocked customer or vendor. This can be done on the customer/vendor card, in the General section. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a47f10ac-a088-4f2d-83fa-c1f8b1077b9d.png)


## 🔹 How to use

Below is the list of all available actions included within this functionality.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-0a2fbf2c-947c-482e-b111-5bf766ffa336.png)

**Local banks**

This action will import all the information about state registered banks - name, address, contact info, homepage.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-2cb4e417-1154-4196-9c33-26d2ae6e3ef3.png)

**Currencies**

This action provide complete exchange currency list. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-d7d5ec3c-b31c-42e2-84de-7bea101b71f9.png)

It also provides NBS exchange rates import - through daily job, or action when needed. 
Daily jobs settings are placed within Job queue entry, where parameters can be edited if necessary. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a64a14bc-1724-41ae-a13a-99e646b19f61.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-fbca2187-78ec-4670-b099-ed2afb61958b.png)

**Activities**

Provides info of designated industry groups. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-586304f8-5c16-4848-a0f1-5bbad73f51ff.png)

**Territory regions**

Updates information about state regions:

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b9ee9757-9c75-4093-b9be-857dcd55212d.png)

**Countries**

It downloads countries database.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-1d25ee03-b7bd-41b9-89af-c57a675bf3f3.png)


**Partner data**

This action can be called through customers/vendors cards:

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-132daba1-a8fa-4b1c-898d-844d41cccedd.png)

It updates partner's data information - name, address, region, registration date, activity ...It is necessary to have Registration no. recorded on Customer/Vendor card in order for this action to work. It can also help to create new contact - by adding only registration no., the rest of data will be inserted.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-120f9134-f91b-48fa-a21b-8cebc6dcb3fa.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a3536f95-a525-4d0e-973a-580f310fed1f.png)

It also serves to link industry activity to contacts and can be used further for marketing segmentation for different industry activities. 
New contact can be also created from the Contact list:

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-f856d4b2-ca9a-4938-9462-5cb78eb5ef69.png)

New window will open, to type either Registration no, or VAT registration no. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-daf44b76-6b8a-4739-ab3f-ad75afac8657.png)

With confirmation, company data will show, and with confirmation, new contact is created.


**Customer/Vendor bank accounts**

It is enabled to insert and update partner's bank accounts. This action can be initiated for all customers and vendors, or for particular ones, through customer/vendor cards. 
It works only if VAT registration number is familiar. 


**Daily jobs for currencies and bank list update**

It is possible to set up daily jobs, actions that will occur on daily basis, on the exact time, to update the last published exchange currency list and bank list.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b1b7d61c-537f-4f59-91c5-4b1a770cdb92.png)

## 🔹 Import data from NBS

Importing a list of contacts could be done by invoking these two actions:

1. Download Excel template 

2. Customer/Vendor from Excel 
 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-ae3e5529-0250-4523-b5c3-45c4524dc909.png)

_**1.Download Excel template**_ -  Excel contains all important data for creating a contact card (customer and vendor)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e76fbe1a-9082-4f87-96e8-759881271639.png)

The following fields should be filled in:
- VAT Registration No.
- Registration No.
- Customer Templates 
- Vendor Templates
- Old customer No - if you transfer data from the previous software
- Old customer name if you transfer data from the previous software
- Old vendor No - if you transfer data from previous software
- Old vendor name - if you transfer data from the previous software

Mandatory fields that need to be filled in are VAT Registration No. or Registration No., Customer Templates and Vendor Templates. If there isn't  such data, contact, customer and vendor won't be created . Other fields from the table should be  filled in if you need that data.


**_2.Customer/Vendor from Excel_** -  Invoking this action the data will be imported from Excel

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-c00ca2e9-3058-434d-b163-52173861aafa.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-d8cd3694-f996-402c-b37f-0f44be42c5fd.png)

On the request page button choose will allow us to select the excel document that we want to import. If any vat registration number is not correct, you will receive error message.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-eb0d8f60-f94b-4d47-b91d-ee575b1b5725.png)

# 🔶 EPE - Banking and Electronic Payment

## 🔹 Set up bank accounts

The first setting when creating a bank account refers to the number series. In the search bar, enter No. Series and create it. After that, you need to set up that number series on the General Ledger Setup page.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5c30694b-49d8-414d-ab97-0c2d6bd7b1a1.png)

After that enter in the search Electronic Payment menu. Action New will open a new bank card.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5469d6b3-c04d-4831-993b-ac3d700c2b53.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5d5c3e55-4a5b-4a6d-a7fc-f46725a63c8e.png)

**How to set up bank accounts**

It is necessary to set up bank accounts – posting groups, currency, account number, no. series, source codes. For each bank you can set up **General journal template**, defining type – Electronic payment, Bal. Account type – Bank account, No. series, and Source code.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-42d60968-ee34-423e-9377-56c2cc02a7bf.png)

You can set up _General journal batches_ for each bank: 
- _Copy VAT setup to journal lines_ (whether the program calculates VAT for accounts and balancing accounts on the journal lines of the selected journal batch)
- _Insert XML data ports_ requires to complete setup, depending on bank client, both for file imports and exports

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-f57f2548-a530-4f5b-b77b-a2929a47b035.png)

No series and XMPL port need to be entered on General Journal Batch.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-41f42cd1-aa94-4e77-9d6e-d37ca94381bf.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-3a2ce683-5ea3-44a1-8026-cf33a7386f74.png)


## 🔹 Payment suggestions

**How to create vendors payment suggestion**

Go to _Electronic payment menu_. Select bank you want to work with. Next step is to choose Preparation - El. payment journal will open. Choose option _Prepare/Suggest_ _vendor payments_. In new window, define important filters: 

- _Last payment date_: Last invoice date that will be included in payment suggestions; all entries before that date and on the date will be included
- _Use vendor priority_: if there are limited payment funds, type in Available amount LCY and along with this filed the system will suggest lines by priority until this limit is entirely used
- _Posting date_
- _Summarize per vendor_: activate this option if all vendor entries need to show as summarized in one line
-  _New doc. no. per line_ - type manually if no. series are not set up
If there are already suggested lines in other journal batch, the system will show warning, escaping the possibility to have duplicated payments:

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-36743dc0-ab18-4f5b-94e1-23c8ef7b936b.png)

**Vendor payments confirmation**
   
Next step is to select and confirm lines for payment. If all the lines need to be selected, choose _Related/Payments/Confirmation_:

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-aa4b5efb-13da-4061-8bac-3ebfaaab325d.png)

Payment lines will be found in _Confirmation_ at the Electronic payment menu:

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-cbf8f88c-de97-4002-a1d8-700a2e109763.png)

**How to create employee payment suggestion**

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-c30bec29-2ec4-4a79-a5d1-71a988be407d.png)


Similar to Vendor payment suggestion, go to Electronic payment menu, choose Preparation :

1. Suggest Vendor Payments.

2. Suggest Employee Payments.

Next thing to fill in is the request page

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-d1a785a7-1d7b-4510-98b7-98fc6245bbda.png)

## 🔹 Payment import and export files

**How to export payment journal lines file**

After the payment lines for vendors and/or employees are confirmed, these can be exported as txt. file, ready for import within the electronic payment app.

To export this file, go to _Confirmation/Related/Payments/E-Payment export_:

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-ad47fcbd-125d-4563-8582-d5475136063f.png)


**How to import bank statement**

From Electronic payment menu select _Statement_:

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-518a276a-51c3-4c0e-99ac-653c78f046b8.png)

Next, go to _Related/Payments/E-payment import_

New window will appear, choose file for import (previously exported from el. payment app).
During importing process, the system searches for customers/vendors by bank account. If there is no bank account on customer/vendor card, there will be a notification warning.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-ea5d9778-f75f-49b7-ac66-1c153d3c4eb7.png)

Even though some customer/vendors have not been found, all the transaction will be imported. Depending on side (Debit/Credit), the system will choose Account type (Vendor or Customer) leaving account no. empty if those lines have not been found. 

If payment needs to post as prepayment, there is a filed _Prepayment_ that has to be checked.

Vendor and customer ledger entries that are found by credit reference no. will be selected for application in "Applies to doc. no". If desired, further entries application can be completed through this journal. 

After regular control of the statement, it can be posted through "Post" action on header.


## 🔹 Sales & Receivables Setup

On the Sales & Receivables Setup page there is a field Def. Credit Ref. Formula Code. The field is adjusted and the formula is defined for further recognition. The field will be filled in on sales invoices and on posted sales invoices.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-856fe800-a28f-430f-96ec-7c1dfdb5bb51.png)

To create a code, choose select from full list.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-7a61bda3-1953-4965-a2ee-584e3b134a0d.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-901db977-fe3b-49f3-8ec0-01fda55cb7df.png)

1. Code name is entered
2. Enter the description for the code
3. Model - it can be filled in, it is not a mandatory field
4. Formula - gives us a list where we can choose parameters
5. The maximum number of parameters allowed to be selected


Sales invoices - Invoice Detailes
![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-92aa0fc9-7589-4b9d-86c6-3a1261287799.png)

Posted sales invoice - Invoice Detailes
![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b5d02bde-9982-40ba-888c-1bcb8b28e8f7.png)

The Credit Reference No field will also be filled in on the statement. When importing txt format.


# 🔶  CCV - Contact Customer Vendor same No

##  🔹 Create Contacts from Customers

This processing should be started if the Customer was first created from the Customer table and the Customer/Vendor same No. setting was not active (if the setting is active, the contact would be created automatically). So, the Customer (which was entered before the setting) should also be in the contact list. To ensure this, it is necessary to make the previously described settings, and then start processing:

1. In the quick search type: Create Contact from Customer
2. Enter the required Customer filters on the form
3. OK

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-8b8ebd48-d4cb-4b83-aba4-914e3cf63a93.png)

Contact with the same number as the Customer is now in the contact list.

##  🔹 Create Contacts from Vendors

This processing should be started if the Vendor was first created from the Vendor table and the Customer/Vendor same No. setting was not active (if the setting is active, the contact would be created automatically). So, the Vendor (which was entered before the setting) should also be in the contact list. To ensure this, it is necessary to make the previously described settings, and then start processing:

1. In the quick search type: Create Contact from Vendors
2. Enter the required Vendor filters on the form
3. OK

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-fbcdcecf-085d-4cb5-b198-e795656bdc18.png)

Contact with the same number as the Vendor is now in the contact list.

##  🔹 Creating a Customer from a Contact card
 Setup
In order to use this functionality, it is first necessary to define the Number series: 

1. In a quick search type Sales and Receivables Setup 
2. On the tab Number Series, define the Customer Nos

_Hint:_ 
_Number series for Customers can be the same as for Contacts, or they can be different, in which case if a Customer is created first, Contact with the same Number series as the Customer will be created automatically. [Check link](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-create-contacts-from-customers)_

 Creating
1. Go to Contacts
2. Click New, or find an already created contact
3. Fill in the required fields (No., Name, Adress...)
4. Go to Actions-> Functions->Create as->Customer
5. Choose the appropriate Customer template

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-378d1aac-5132-459c-9c9f-8a10f4e68c07.png)

Check the Customers list, there should be a Customer with the same number and data as the contact and with the settings as the selected [template](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-customer-vendor-templates).

##  🔹 Creating a Vendor from a Contact card
### ▪️ Setup
In order to use this functionality, it is first necessary to define the Number series: 

1. In a quick search type Purchase and Payables Setup
2. On the tab Number Series, define the Vendor Nos

_Hint:_ 
__Number series for Vendors can be the same as for Contacts, or they can be different, in which case if a Vendor is created first, Contact with the same Number series as the Vendor will be created automatically. [Check link](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-create-contacts-from-vendors)

### ▪️ Creating
1. Go to Contacts
2. Click New, or find an already created contact
3. Fill in the required fields (No., Name, Adress...)
4. Go to Actions-> Functions->Create as->Vendor
5. Choose the appropriate Vendor template

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5385b0bf-66dd-4702-be1d-5696bfe4e8a4.png)

Check the Vendors list, there should be a Vendor with the same number and data as the contact and with the settings as the selected.

##   🔹 Customer Vendor-templates

Customer/Vendor templates are used to map the data from the contact to the Customer/Vendor. The Customer/Vendor card gets some more features that are defined for the group of Customer/Vendor on the template card, e.g. posting groups, country codes, territories, payments... These are additional data, which the contact does not have, and which greatly affect the transactions that will be performed later with the Customer/Vendor.

###  ▪️ Setup
Typically, the system offers templates that are created on **_Contact Conversion Templates_** only when creating a customer from a contact card. In order to be able to use appropriate templates for both Customers and Vendors, it is necessary to enable this functionality first. In the quick search, type _**Feature Management**_, in the newly opened window it is necessary to enable the option _**Feature Update: Conversion templates to convert contacts to vendors and employees**_

### ▪️ Vendor templates

 Setup

1. In the quick search type _**Vendor templates**_
2. Choose New

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-51bb566d-4c4e-45ae-b1f7-0e606a574e1d.png)

3. On _**the _**General tab**_**_ enter Code, Description, Contact Type

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-1c13600d-6ec0-4da0-9b7f-74301b908f68.png)

4. On _**the Invoicing tab**_ enter appropriate posting details (such as Gen.Bus.Posting Group, VAT Bus. Posting Group, Customer Posting Group)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-abfd0455-0087-47c7-9da2-efb3b78988e5.png)

5. On **_the Payments tab_** enter the payment settings.

### ▪️ Customer templates

Setup

1. In the quick search type _**Customer templates**

2. Choose New

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-dff69a1c-989c-402b-8c70-cc276b9d68a8.png)

3. On _**the _**General tab**_**_ enter Code, Description, Contact Type

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-7bfc0492-221f-4873-8839-d64492d6d65d.png)

4. On _**the Invoicing tab**_ enter appropriate posting details (such as Gen.Bus.Posting Group, VAT Bus. Posting Group, Customer Posting Group), Prices and Discounts

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-88ed63ad-2830-4bf5-ae61-a4428b272bbe.png)

5. On **_the Payments tab_** enter the payment settings.

# 🔶 PHI - Physical inventory posting

## 🔹 Physical inventory order

This functionality provides possibility to do physical inventories, besides Physical inventories journal.

Its benefit lies in the fact to have additional option to organize whole process according to rule, one location, one physical inventory order. 
Counting goes for one order and one location. 

Inventories can be counted multiple times for one order/location, for example when item groups need to be assigned to different employees.

_The steps go as it follows:_

1.	Physical inventories order creation – for expected quantities are filled in from system information

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e997b2be-873e-47a9-87c5-175778912c7a.png)

2.	Calculation inventory creation – from phys. inventory order, one or more

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-fca464c2-cd89-43b3-8151-4741594cb80d.png)

3.	Register of counted quantity in calculation of inventories – manual entry or importing csv file.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b873f6c9-57cb-4b47-9aa5-1c6dc0fea159.png)


4.	Physical inventory order posting – at the end of the process of calculating, counting and recording

**Setup:**

In order to use this functionality, go to _Inventory setup_, _Numbering tab_ and set fields for Physical inventory orders series no. and Posted inventory no. series no.

**Details on physical inventory order creation:** 

1.	In the header of this document are information about the way to complete this activity, and in lines are information on items and locations.
   
Document header:
-	No.
-	Description
-	Location code
-	Responsible employee
-	Responsible inventory order employee
-	General product posting group
-	General business posting group
-	Order date
-	Posting date
-	Dimensions

2.	The next step is to  activate _Calculate lines_ option from the ribbon. This option calculates recorded inventories by defined filters
   
It is necessary to turn on option „Calculate qty expected“ in order for the system to suggest qty on hand.
This processing will fill in physical inventory order lines with calculated quantity in column Exp.qty. 

The column _Use item tracking_ shows if there is tracking or not.
For each line with tracking, information on tracking for calculated qty is displayed through option _Line-Item tracking lines – Expected item tracking lines._ 

**Create new recordings**

As mentioned, this process is to be done through order and it can be more than one, usually depending on employees no, responsible for this activity.

Inventories counting list is a document for recording physical actual inventories qty found or counted on actual locations. 
This document is created through option _Make new recording_.
If we don't select/filter, it will count for all the lines from physical inventory order.

To create counting of items from the order, go to _Navigate – Order – Recording:_

Counting and recording was created for all the lines from the order. Counting shows 0 qtys as we need to enter physical qtys that we found on a certain location. If for one item needs to enter data in more lines, mark the line you want to copy and click Functions – copy line- enter no. of copies and click ok. This will create as many lines with the same data.

On your physical inventory list, you need to fill in with phys. qty and information about serial no. or lot no., if items have tracking codes. 

This list can be printed out.

**After counting and recording:**

Besides manual process of filling out the counted quantities, the lines can be filled in through .txt files. There is a function _Export recording lines_. Complete the list with recorder quantities and go to option Import recording lines. It should automatically add order lines. For those lines you have counted and recorded items, the column _Recorded_ is going to be checked and you won't be able to import file/lines before you uncheck field. 

When this completed, it is necessary to check in option _Finished_. There is an option Reopen, in case this document has to re-edit. 

**Physical inventory order posting:**

When counting and recording are finished, the system connected and coupled lines from initial order with lines from the physical recording list. It is shown in order lines. On the initial order document, it is visible that recording is finished and in lines counted quantities and no. of counted (recorded) lines. 

If the process is truly completed, change the status to _Finished_. The system will automatically calculate surpluses and shortages according to serial nos or lot nos.

You can check tracking lines for each lines separately.
This order can be printed. When all done, it is needed to post the order. The result is Posted physical inventory order and its entries. 

**Physical inventories order entries:**

In this example, we have one item with lot no. That has a surplus and shortage in other lot no.
It will post positive and negative differences. Lots do have different unit price as well.

|  Item no.|  Lot no.| Quantity exp. | Quantity recorded |  Direct unit price|  Unit price|
|--|--|--|--|--|--|
| A00029| 12345 | 5 |3| 1000|925  |
|A00029  |  101112|3  | 5| 800|  925|

The first line should be posted as negative correction, the second line as a positive correction.

The positive correction post with average Unit price, negative corrected are valued according to item costing method - items actual cost. 

**Examples on physical inventory orders:**

Let’s assume our item costing method is FIFO and provide some data on items in order to show value entries resulted after posting surplus or shortage of inventory with two different lots. Another assumption is that Automatic cost adjustment is set to "always". For this reason, average unit price will adjust to actual cost of item according to Cost method, each time shortage(neg. correction) is posted.

**Example 1 - Surplus, one lot.no**

|Item ledger entry type|Item ledger qty.  |Cost amount(actual)  | Cost per Unit | Cost posted to G/L |
|--|--|--|--|--|
|  Pos. adjustment| +1 |  +925|+925  |  +925|

**Example 2 - Shortage, 1 piece, two lot nos.**

_Information on example_:
Quantity before ph. Inv.: 

- 1st purchase, lot.1, 2 pcs, Cost: 1000                          
- 2st purchase lot 2: 5 pcs, Cost: 800

_Value entries:_

|Item ledger entry type|Item ledger qty.  |Cost amount(actual)  |Cost per Unit  |Cost posted to G/L  |Entry no.  |
|--|--|--|--|--|--|
|  Neg. adjustment| -1 | -925 | -925 | -925 | 1 |
|  Neg. adjustment|  0|-75  | -75 |  -75| 2|
                                           
Posting will cause two value entries, one with item ledger entry -1 and the second entry that adds/subtracts amount in order to set it equal to Actual item cost (in this case 1000, from the fist purchase)

**Example 2 – shortage of 3 items, two lot nos.**

Quantity before physical inventory order:

- 1st purchase lot.1, 1 pcs, Cost per unit 1000
- 2st purchase lot 2, 5 pcs, Cost per unit 800

_Value entries:_

|Item ledger entry type  |Item ledger qty.  | Cost amount (actual) | Cost per Unit |  Cost posted to G/L|Entry no.  |
|--|--|--|--|--|--|
| Neg. adjustment | -1 | -925 | -925 | -925 | 1 |
| Neg. adjustment |  0|  -75| -75 | -75 |2|
| Neg. adjustment |-2  | -1850 |-925  | -1850 |3  |
|Neg. adjustment | 0|+250 | +125|+250|4

In this scenario, two additional value entries occur to equalize the posting to the value of item actual cost (1000+800)

**Example 3, shortage, serial no.**

Information: 
- purchase 1, serial no 123, 1000 value
- Purchase 2, Serial no 234, 800 value

_Value entries:_
                                                     
Here we can have a situation of item shortage. As explained, this shortage values with actual item cost, the value entries would show:

|Item ledger entry type| Item ledger qty. | Cost amount (actual) |Cost per Unit | Cost posted to G/L | Entry no. |
|--|--|--|--|--|--|
| Neg. adjustment |-1  | -900 |-900  | -900| 1 |
|Neg. adjustment|0|-100|-100|-100|2

**Items reclassification**

In cases there are similar items, according to accounting rules, and one is a surplus, other shortage, it is allowed to reclassify one to another. 

For that matter, you can use the Assembly order. If Item 1 has a surplus and Item 2 shortage, you can "reclassify" the first item into the second one.

Choose Item 1 in the Assembly order general tab and turn on _Reclassification_ button.

Post the assembly order. After that, re-calculate items quantity in order to get visible changes after reclassification through assembly order. 

It will be necessary to re-open recording and physical inventory order status afterwards.

## 🔹 Items reclassification journals

Item reclassification journal can be used for item characteristics changes – variant, dimensions, guarantee expiry date, items tracking codes. 

In order to use this functionality, here are the steps to follow:

1.	Find this journal in Quick search engine - Items reclassification journals
2.	Define field in Journal lines
-	Posting date
-	Item no.
-	Location code/bin code: old codes
-	New location code/new bin code: type new code
-	Variant code, dimension code: old variant, dimension code
-	New variant column, new dimension code column: type new variant or new dimension code
-	Quantity: enter quantity for reclassification
-	Applies to entry: use this field when you want to connect original entry with reclassification entry

3.	If you want to reclassify items with tracking, tracking information can be changed within _Navigate/Lines/Item tracking lines_. On item reclassification lines add information about old and new item tracking serial nos/lot nos/date
4. Post reclassification journal and check items ledger entries 

## 🔹 Physical inventory posting

Physical inventories calculation and posting are done throughout Physical inventory journal. The whole process goes as described below.

**Physical inventories calculation:**

1. This processing activates through function _Actions – Functions – Calculate inventory_.	The system automatically counts all inventories on hand based on defined processing parameters and enters data about inventories count at physical inventory journal lines.

2.	  New window opens, to enter data:
-	Posting date
-	Document no.
-	Items not on inventory
-	Include items without transactions: option to select "yes"
-	By dimensions:

Filter: Item – possible selection by item/items

Filter by: 
- Locations filter
-	Bin filter

3.	Click "ok", and processing will count remaining inventories, according to pre-defined criteria.
4.	Next step is to print _Physical inventory list_: 
-	There is a possibility to print out with or without information on calculated inventories 
-	There is an option to _Show serial/lot number_ if desired


**Physical inventories counting**

Next step is to physically count inventories and fill in Physical inventories list by members of physical inventories commission.

1. Data from Physical inventories list are then being entered on Physical inventories journal lines, in field _Quantity(physical inventories)_. After that, the system automatically calculates and shows differences in Quantity column and changes Entry type from initial Positive correction to Negative correction, if the counted quantity is bigger than calculated.
2. Depending on Entry type, next is to choose appropriate General business posting group and to post this journal lines
- For _Positive corrections_ (on lines that have registered surplus and the lines without difference between quantity calculated through system processing and physical inventories counting quantity), enter general business posting group for SURPLUS.
- For _Negative corrections_, on lines with registered shortage of inventories – enter general business posting group SHORTAGE.

_NOTE_: According to VAT regulation, it is necessary to post VAT inventories shortage. That is to be done through Posting journal as a separate activity to physical inventory posting.

**Physical inventory by lots/serial nos./variants**

Physical inventory can hold items with tracking codes or variants. For these items, on Physical inventory journal lines, after Inventory calculation, there will be fields filled with Lot/Serial nos. information, and for items with variants there is a field for variant code.
1.	If after counting inventories turns out there is a serial number that was not on recorded inventories, that serial number has to reclassify.

In that scenario, go and process one more time Inventories calculation with filter of that item and Serial no./Lot no. There will be new journal line with 0 quantity and serial/lot no. Enter number in Quantity field and post journal line.


2.	If after counting certain item quantity with tracking or variant needs to reclassify due to exact physical inventories count, you can use functionality for _Items reclassification_.

# 🔶 REP - Reporting

## 🔹 Customer-IOP

Customer - IOP is a report that shows customer's invoices that are partially paid or not paid.

Type in the search bar Customer - IOP. The following options are available on the open page:

**Options**:
- _**Show Customers Without Open Entries:**_ show customers without open entries in the report.
- **_Show Amounts in LCY:_** set field to print all amounts on a report in LCY. If the field is not set, amounts on reports are shown in foreign currency and in domestic currency, both.

**Filter: Customer** 
- **_No_:** choose customer no. if needed.

**Filter totals by:**
- **_Date Filter:_** enter period for a date that entries should be printed.
- _**Customer Posting Group Filter:**_ choose customer posting groups that you want to filter when printing report.

Choose _Print_ or _Preview_ action to print or show a document.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-995a2d60-878b-4dc4-990c-a41a8f9f1eeb.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a07565bb-5cec-47b5-b98e-7ce31a6db994.png)

## 🔹 Vendor-IOP

Vendor - IOP is a report that shows vendor's invoices that are partially paid or not paid.

Type in the search bar Vendor - IOP. The following options are available on the open page:

**Options**:
- _**Show Vendors Without Open Entries:**_ show vendors without open entries in the report.
- **_Show Amounts in LCY:_** set field to print all amounts on a report in LCY. If the field is not set, amounts on reports are shown in foreign currency and in domestic currency, both.

**Filter: Vendor** 
- **_No_:** choose vendor no. if needed.

**Filter totals by:**
- **_Date Filter:_** enter period for a date that entries should be printed.
- _**Vendor Posting Group Filter:**_ choose vendor posting groups that you want to filter when printing report.

Choose _Print_ or _Preview_ action to print or show a document.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-59063f5b-2eb8-43a2-a2c4-37ea9860f663.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-6282561c-a28c-4f04-b030-3a288f40b802.png)

## 🔹 Purchase Price Calculation 

The purchase calculation shows the item charge costs associated with that receipt as well as the unit cost
LVT (domestic currency) and DVT (foreign currency).

This report can be printed from the _**Posted Purchase Receipt Document**_.

Type in the search bar _Posted Purchase Receipt Document_. On the open list click on the _Posted Purchase Receipt Document Number_ to print the report. At the _Actions_ tab select _Purchase Price Calculation_. 

![image](https://github.com/user-attachments/assets/4a2ad7eb-d834-4de9-9258-6dceff15d8fe)

![image](https://github.com/user-attachments/assets/6e1a271a-0bbe-4924-963a-cdbeab01c8a9)

The following options are available on the open page:

- _Show Value Entries_ 
- _Show amounts in ACY_

**Filter Purch. Rcpt. Line**
- _Document No._

Choose _Print_ or _Preview_ action to print or show a document.

## 🔹 NPS Inventory-Transaction Detail

This report shows the value and quantity changes in the condition of items by locations and document numbers.
The changes of items can be tracked by their seral numbers / lots.

The report can be used to manage the issuance of reminders or to prepare liquidity analyses.

Type in the search bar _NPS Inventory - Transaction Detail_. The following options are available on the open page:

**Options:**

- _New Page per Item_: 
- _Sort by Date_: 
- _Show output at actual prices_: 
- _Show Summary_:
- _Hide Transit Location_: 
- _Show items without entries_:

**Filter: _Item_**

- _No_
- _Description_
- _Assembly BOM_
- _Inventory Posting Group_

**_Filter totals by_:**

- _Date Filter_

**Filter: Item Ledger Entry**
- _Entry Type_

By clicking the button _Preview_ on the request page, the report will be presented.

_Differences from standard reports_

Added columns: 
- _Serial No._
- _Code_
- _Client Name_
- _Location_
- _Inventory_
- _Price_
- _Increases Value_
- _Decreases Value_ 
- _Inventory Value_

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-18a30a31-f56e-49ab-8a0a-4fc3e6572610.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-3c7e50be-22ee-4db8-99da-90ff6661162c.png)

## 🔹 Stock List

Stock list is a report that shows the availability of items by location in the quantity expressed in their units of measure.
The availability of items can be tracked by their serial numbers / lots.

Type in the search bar _Stock List_. The following options are available on the open page:

**Options:**
- _On Date:_ choose the date.
- _Show Items Without Inventory_
- _Show Item Tracking_
- _Show Item Variant_
- _Show Variants And Tracking_
- _Show Bin Content_
- _Show Low Details_

**Filter: Item**
- _No_
- _Item Category Code_

**Filter totals by:** 
- Location Filter
- Bin Filter

Choose _Print_ or _Preview_ action to print or show a document.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b29d93ec-5144-4c77-b8a9-af50a73bc6ab.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-bbb0c1d5-bdc9-4b95-8d7d-919d9ea5f89f.png)

## 🔹 NPS Customer - Detail Trial Balance

Shows a detail trial balance with entries for selected customers for a selected period. This report provides with further details on Customer balance accounts. It also comes with enhanced possibility of viewing customer ledger entries by customer posting group. The report can be used at the close of an accounting period, for example, or for an audit.

Type in the search bar _NPS Customer - Detail Trial Balance_. The following options are available on the open page:

**Options:**

**_Show amounts in LCY:_** Place a check mark in the check box if you want amounts in the report to be displayed in LCY.

**_New page per customer:_** Place a check mark in the check box if you want each customer's detail trial balance to be printed on a separate page.

**_Exclude Customers That Have a Balance Only:_** Place a check mark in the check box if you want entries displayed for customers that have a balance but do not have a net change during the selected time period.

**Filter: Customer**

**_No:_** choose customer no. if necessary

**Filter totals by:**

**_Customer Posting Group Filter_**: choose vendor posting groups that you want to filter when printing report

**_Date Filter:_** enter period for a date that entries should be printed

You can print balance to date for all customers, by vendor posting groups or you can choose only one.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-20c526aa-dc03-461e-bbf4-b6a81a63ff60.png)

By clicking the button _Preview_ on the request page, the report will be presented.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-96621847-4172-4904-8327-65e94ed98651.png)

Differences from standard reports
Customer posting group filtering enabled, the report shows the amount relative to the set of customer posting group filter.

## 🔹 NPS Customer - Summary Aging Simp

This report shows a list of the customers' balances due in LCY divided into seven time periods: not overdue; 0-30 days overdue; 31-60 days overdue; 61-90 days overdue; 91-180 days overdue; 181-360 days overdue; and more than 360 days overdue. 


The report can be used to manage the issuance of reminders or to prepare liquidity analyses.

Type in the search bar _NPS Customer - Summary Aging Simp._ The following options are available on the open page:

**Options:**

- **_Starting Date_:** Enter a date to specify the beginning of the period covered by the report.

**Filter: _Customer_**

- _No_
- _Search name_
- _Statistics Group_
- _Payment Terms Code_

**_Filter totals by:_**

- _Customer posting group_

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-7cabbd73-1025-4807-9c1c-c3d17d7f73b3.png)

By clicking the button _Preview_ on the request page, the report will be presented.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-88fd82bf-bade-4247-b556-4a82210e9247.png)

**Differences from standard reports**

Customer posting group filtering enabled, the report shows the amount relative to the set of customer posting group filter, additional option to print the amount in LCY, customers' balances due in LCY divided into seven time periods (added 181-360 days overdue; and more than 360 days overdue).

## 🔹 NPS Customer - Sales List

This report shows sales per customer within time period.

Enhancements comes with the option for filtering by Customer Posting Group.

Type in the search bar NPS Customer - Sales List. The following options are available on the open page:

**_Options_**:

- **_Amounts (LCY) Greater Than:_** Specifies an amount so that the report will only include those customers to which you have sold more than this amount within the specified dates.
- _**Hide Address Detail:**_ Place a check mark in the check box if you do not want the report to show address details for each customer.

**Filter: Customer**
- _**No:**_ enter customer number if desired

**Filter totals by:** 
- _**Date Filter:**_  to select a time period
- _**Customer posting group:**_ to select specific customer posting group

It can be processed and previewed without filters. It will show even Customers with 0 LCY balance.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-752e2305-92ca-4f75-bcd9-f3202ecacf81.png)

By clicking the button _Preview_ on the request page, the report will be presented.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5d50d149-98cf-467a-b5b2-8b09a0ea540f.png)

_Differences from standard reports_
Customer posting group filtering enabled, the report shows the amount relative to the set of customer posting group filter.

## 🔹 NPS-Customer Balance to Date

This report helps to inquire information about balance per customer on the specific date. 
It shows all the customers that have open balance. The report can, for example, be used at the close of an accounting period or fiscal year.

Enhancements comes with the option for filtering by _Customer Posting Group_.

Type in the search bar _NPS Customer - Balance to Date_. The following options are available on the open page:

**Options:**

- **_Ending Date:_** Specifies the last date until which information in the report is shown. Choose ending date, this option is required.
- **_Show amounts in LCY:_** Specifies if amounts in the report are displayed in LCY. Check if needed, if you leave the check box blank, amounts are shown in foreign currencies.
- **_New page per customer:_** Specifies if each customer balance is printed on a separate page, in case two or more customers are included in the report.
- **_Include Unapplied Entries:_** Specifies if unapplied entries are included in the report.
- **_Show Entries with Zero Balance:_** Specifies if the report must include entries with a balance of 0. By default, the report only includes entries with positive or negative balance.

**Filter: Customer**

- _No_
- _Blocked_
- _Search name_

**Filter totals by:** 
- _Customer posting group_
- _Date_

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-f740f7c4-c793-4be5-b85f-ec4af0a774df.png)

By clicking the button _Preview_ on the request page, the report will be presented.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-570b5a69-423b-4149-8c64-a44d746b4061.png)

_Differences from standard reports_
Customer posting group filtering enabled, the report shows the amount relative to the set of customer posting group filter.

## 🔹 NPS Customer - Trial Balance

This report shows a detail balance for selected customers. You can use the report to verify that the balance for a customer posting group is equal to the balance on the corresponding G/L account on a certain date. It shows changes on both Debit and Credit side. It shows the balance at the beginning and the end of the period among with Net changes in between.

The report can, for example, be used at the close of an accounting period or fiscal year.

Enhancements comes with the option for filtering by _Customer Posting Group_. You can print Trial Balance to date for a Customer or Customer Posting Groups.

Type in the search bar _NPS Customer - Trial Balance_. The following options are available on the open page:

**Filter: _Customer Posting Group_**

Choose if needed to check the report for a certain customer posting group.

**Filter: _Customer_**

Select _**No.**_ if you want to check a report for a certain customer.

**_Filter totals by:_**

- _**Date Filter**_: Here you need to enter the date period for the report of your interest. It is necessary step in order to get the report rendered and previewed.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-2a15d37b-2573-4ea0-a545-89b898238928.png)

By clicking the button _Preview_ on the request page, the report will be presented.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-2e0efb12-434f-4183-9fa3-8dc4a0397b72.png)

_Differences from standard reports_
Customer posting group filtering enabled, the report shows the amount relative to the set of customer posting group filter


## 🔹 NPS Vendor - Balance to Date

This report helps to inquire information about balance per vendor on the specific date. It shows all the vendors that have open balance. The report can, for example, be used at the close of an accounting period or fiscal year.

Enhancements comes with the option for filtering by Vendor Posting Group.

Type in the search bar NPS Vendor- Balance to Date. The following options are available on the open page:

**Options:**

**_Show amounts in LCY:_** Specifies if amounts in the report are displayed in LCY. Check if needed, if you leave the check box blank, amounts are shown in foreign currencies.

**_New page per Vendor:_** Specifies if each vendor balance is printed on a separate page, in case two or more vendors are included in the report.

**_Include Unapplied Entries:_** Specifies if unapplied entries are included in the report.

**_Show Entries with Zero Balance:_** Specifies if the report must include entries with a balance of 0. By default, the report only includes entries with positive or negative balance.

**_Use External Document No:_** Specifies if you want to print the vendor's document numbers, such as the invoice number, for all transactions. Clear this check box to print only internal document numbers.

**Filter: Vendor**

- _No._
- _Search name_
- _Blocked_

**Filter totals by:**

- _Date Filter_
- _Vendor posting group_

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e781a346-1239-4c42-a344-7a28cb906b4e.png)

By clicking the button _Preview_ on the request page, the report will be presented.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-31c1f85c-1a1d-4dd1-982a-54e564e5e142.png)

_Differences from standard reports_
Vendor posting group filtering enabled, the report shows the amount relative to the set of vendor posting group filter.

## 🔹 NPS Vendor - Detail Trial Balance

Shows a detail trial balance with entries for selected vendors during a selected period. This report provides further details on vendor balance accounts. It also comes with enhanced possibility of viewing vendor ledger entries by vendor posting group. 

The report can be used at the close of an accounting period, for example, or for an audit.

Each transaction is shown by the document type such as Invoice, Credit Memo, Compensation, Payment. 

Type in the search bar NPS Vendor - Detail Trial Balance. The following options are available on the open page:

**Options**:

- **_Show Amounts in LCY:_** set field to print all amounts on a report in LCY. If the field is not set, amounts on reports are shown in foreign currency and in domestic currency, both.

- **_New Page per Vendor:_** set a field to print each vendor on a separate page in case two or more are included in the report.

- **_Exclude Vendor that have a balance only_:** set field not to print entries for vendors that have only balance in a certain period, but do not have any posted entries for the period.

**Filter: Vendor** 

- **_No_:** choose vendor no. if necessary

**Filter totals by:**

- **_Vendor Posting Group Filter:_** choose vendor posting groups that you want to filter when printing report

- **_Date Filter:_** enter period for a date that entries should be printed

You can print balance to date for all vendors, by vendor posting groups or you can choose only one.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-4e82e627-c659-44aa-8850-5c04203ec9a5.png)

By clicking the button _Preview_ on the request page, the report will be presented.

_Differences from standard reports_
Vendor posting group filtering enabled, the report shows the amount relative to the set of vendor posting group filter.

## 🔹 NPS Vendor - Purchase List

This is a useful report with attention to all the purchases within the certain time period, summarized per vendor.

Enhancements comes with the option for filtering by Vendor Posting Group.

Type in the search bar NPS Vendor - Purchase List. The following options are available on the open page:

**Options:**

- **_Amounts (LCY) Greater Than:_** Specifies an amount so that the report will only include those vendors to which you have sold more than this amount within the specified dates.

- **_Hide Address Detail:_** Place a check mark in the check box if you do not want the report to show address details for each vendor.

**Filter: Vendor**

- **_No_**: enter vendor number if needed

**Filter totals by:**

- **_Date Filter:_** to select a time period

- **_Vendor Posting Group Filter:_** to select specific vendor posting group

It can be processed and previewed without filters. It will show even Vendors with 0 LCY balance.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-0c18293e-a8f6-4f4d-b1f2-9a783ac8f382.png)

By clicking the button _Preview_ on the request page, the report will be presented.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-3009cbe4-77d5-47dd-803a-aac5a93069e0.png)

_Differences from standard reports_
Vendor posting group filtering enabled, the report shows the amount relative to the set of vendor posting group filter.

## 🔹 NPS Vendor - Summary Aging Simp

This report shows a list of the vendors' balances due in LCY divided into seven time periods: not overdue; 0-30 days overdue; 31-60 days overdue; 61-90 days overdue; 91-180 days overdue; 181-360 days overdue; and more than 360 days overdue.

The report can be used to manage the issuance of reminders or to prepare liquidity analyses.

Type in the search bar NPS Vendor - Summary Aging Simp. The following options are available on the open page:

**Options:**

- _**Starting Date:**_ Enter a date to specify the beginning of the period covered by the report.
- **_Print Amount in LCY:_** Mark if you want to print amounts in LCY.

**Filter: Vendor**
- _No._
- _Search name_
- _Statistics Group_
- _Payment Terms Code_

**Filter totals by:**
- _Vendor Posting Group Filter_

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5fdd38f7-9bf2-4f63-986d-5b4489936988.png)

By clicking the button _Preview_ on the request page, the report will be presented.


![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-bc40b7f2-7400-47ba-a2d9-19ce588e3371.png)

_Differences from standard reports_
Vendor posting group filtering enabled, the report shows the amount relative to the set of vendor posting group filter, additional option to print the amount in LCY, vendors' balances due in LCY divided into seven time periods (added 181-360 days overdue; and more than 360 days overdue).

## 🔹 NPS Vendor - Trial Balance

This report shows the balance in the beginning of the selected period, net changes recorded within the period and ending balance. Amounts are shown in LCY. It shows changes on both Debit and Credit side. 

The report can be used at the close of an accounting period, for example, or for an audit.

Enhancements comes with the option for filtering by _Vendor Posting Group_. You can print Trial Balance to date for a Vendor or Vendor Posting Groups.

Type in the search bar NPS Vendor - Trial Balance. The following options are available on the open page:

**Filter: Vendor Posting Group**

Choose if needed to check the report for a certain vendor posting group.

**Filter: Vendor**

Select _**No.**_ if you want to check a report for a certain vendor.

**Filter totals by:**

- _**Date Filter:**_ Here you need to enter the date period for the report of your interest. It is necessary step in order to get the report rendered and previewed.

By clicking the button _Preview_ on the request page, the report will be presented.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-35ec668e-a7d7-485f-8db2-47ad618db869.png)

_ Differences from standard reports_
Vendor posting group filtering enabled, the report shows the amount relative to the set of vendor posting group filter.

## 🔹 NPS Trial Balance With Start Balance

This report shows Credit and Debit Balance, Net Charge and Net Charge Balance for each G/L Account, group and class of G/L Accounts on the specific date.

Type in the search bar _NPS Trial Balance With Start Balance_. The following options are available on the open page:

**Options:**
- _Data Filter_
- _Rounding Factor_
- _Skip account without Net Change_
- _Print to Excel_

**Filter: G/L Account**

- _No_
- _Account Type_ _(Posting, Heading, Total, Begin-Total, End-Total)_

**Filter totals by:**

- _Dimension_
- _Budget_ 

Choose _Print_ or _Preview_ action to print or show a document.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-8af71057-9143-48ae-9f1e-14eca940e781.png)

_Differences from standard reports_

Added options:
- _Rounding Factor_
- _Skip Account without Net Change_
- _Print to Excel_

Added columns: _Start Balance_, _Net Change Balance_.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-4d792b66-a53e-46be-853e-92a7bfcd7cc6.png)


## 🔹 Vendor - Detail Trial Bal. in Curr. and LVT

Shows a detail trial balance in currency and LVT with entries for selected vendors during a selected period. It also comes with enhanced possibility of viewing vendor ledger entries by vendor posting group. 

Each transaction is shown by the document type such as Payment, Invoice, Credit Memo, Finance Charge Credit Memo.

Type in the search bar _Vendor - Detail Trial Bal. in Curr. and LVT._ The following options are available on the open page:

**Options**:

- **_New Page per Vendor:_** set a field to print each vendor on a separate page in case two or more are included in the report.

- **_Show Foreign Exchange Diff._** 

- **_Show Summary_** 

**Filter: Vendor** 

- **_No_:** choose vendor no. if necessary

**Filter: Vendor Ledger Entry**

- **_Document Type:_** mark document type from list
- **_Vendor Posting Group:_**  choose vendor posting group

**Filter totals by:**

- **_Date Filter:_** enter period for a date that entries should be printed

You can print balance to date for all vendors, by vendor posting groups or you can choose only one.

By clicking the button _Preview_ on the request page, the report will be presented.

## 🔹 Customer - Detail Trial-Bal. in Curr. and LVT.

Shows a detail trial balance in currency and LVT with entries for selected customers during a selected period. It also comes with enhanced possibility of viewing customer ledger entries by customer posting group. 

Each transaction is shown by the document type such as Payment, Invoice, Credit Memo, Finance Charge Credit Memo.

Type in the search bar _Customer - Detail Trial Bal. in Curr. and LVT._ The following options are available on the open page:

**Options**:

- **_New Page per Customer:_** set a field to print each customer on a separate page in case two or more are included in the report.

- **_Show Foreign Exchange Diff._** 

- **_Show Summary_** 

**Filter: Customer** 

- **_No_:** choose customer no. if necessary

**Filter: Customer Ledger Entry**

- **_Document Type:_** mark document type from list
- **_Customer Posting Group:_** choose customer posting group

**Filter totals by:**

- **_Date Filter:_** enter period for a date that entries should be printed

You can print balance to date for all customers, by customer posting groups or you can choose only one.

By clicking the button _Preview_ on the request page, the report will be presented.

## 🔹 Commitent Analysis Summary

This report shows the analysis of Customers, Vendors, Bank Accounts, Employees, Fixed Assets distributed by G/L accounts. The report presents the following data: starting balance, debit amount, credit amount, not due and overdue amounts.

Type in the search bar _Commitent Analysis Summary_. The following options are available on the open page:

- _**Period Length**_

**Filter: G/L Entry**

- _**Posting Date**_: Here you need to enter the date period for the report of your interest. It is necessary step in order to get the report rendered and previewed.
- _**G/L Account No.**_
- _**Source Type**_
- _**Source No.**_

Choose _Print_ or _Preview_ action to print or show a document.

# 🔶 Sending Invoice Outstanding Position

For the purpose of sending Invoice Outstanding Position from BC, the following setup is required. Enter Set Up Email in the search bar.

![image](https://github.com/user-attachments/assets/d4305491-47d5-46ea-b7b9-5a846e8d4d55)

![image](https://github.com/user-attachments/assets/a2adf2e0-7a3b-4258-9565-d38ed07ce956)

**OPTION 1**- Microsoft 365: A shared mailbox from which emails are sent. This setup is intended for users with a Microsoft license.

**OPTION 2** - Current User: Emails are sent from the user currently logged into BC. This setup is also intended for users with a Microsoft license.

**OPTION 3** - SMTP Server: Used to send emails via an external mail server.

**Note:** For sending a large number of emails, it is recommended to use the SMTP option. The parameters for the SMTP server can be obtained from your IT administrators.

Enter **Email Scenario Assignment** in the search bar to assign a scenario for sending IOP using this account.

![image](https://github.com/user-attachments/assets/8131a215-55aa-40c7-85f0-16a637aeb991)

If we want to send Invoice Outstanding Positions from an account that is not the default, it is necessary to assign a scenario. This refers to the shared account.

![image](https://github.com/user-attachments/assets/a412938c-7872-4483-8d5b-65580c931591)

By selecting Customer IOP and Vendor IOP, you enable sending Invoice Outstanding Positions through this email account, which is not the default.

![image](https://github.com/user-attachments/assets/81348998-07db-4b72-b390-15a62f57f20b)

## 🔹 Selecting the report for sending (sales and procurement)

Enter Report Selection – Sales in the search bar. In the usage dropdown, select Customer IOP.

![image](https://github.com/user-attachments/assets/6e293160-31c7-4d06-9559-ff0ec5cc1217)

The same applies for procurement; select Vendor IOP.

**Note:** If needed, the email text can be changed via the Word Layout.

## 🔹 Settings on the customer/vendor card

You need to go to any customer/vendor card to assign the **Document Layout**, which includes the Invoice Outstanding Positions for sending via email. This does not need to be done on every customer card; it is only necessary to configure it once on one card.

![image](https://github.com/user-attachments/assets/80fd80b5-11db-4d2f-b557-60c1cda74bac)

![image](https://github.com/user-attachments/assets/476bdbdd-752d-4503-8b79-26e37aa5e14e)

You will receive a list of reports for sales, and it is necessary to add the path to the email attachment (Invoice Outstanding Position) in the Email Attachment Layout field.

Email Body Layout – It can be changed to include any desired text. You can even set a specific text for a particular customer, so that only they will receive the customized text in their email. The same applies to vendors; you will receive the document layout for procurement. It is also possible to modify the Email Body Layout, and you will need to configure the Email Attachment Layout as well.

## 🔹 Email on the Customer/Vendor Card

For each customer and vendor, it is necessary to enter the **email address and language code** in the Address and Contacts tab. If something is being sent to a foreign customer or vendor, it will be in English if the language code ENG is filled in on their card.

![image](https://github.com/user-attachments/assets/79bec729-e883-4d57-9ac2-56f2bf9ddea2)

## 🔹 Sending Emails
Emails can be sent in bulk from the customer list using the Actions -> Send Invoice Outstanding Position Emails to Customers function, or individually from the customer card. The same applies to vendors.

![image](https://github.com/user-attachments/assets/1538a18f-b24b-45b6-b651-29ee2d09820d)

![image](https://github.com/user-attachments/assets/7bf90815-73ef-40ea-b7dc-0a47452886d8)

![image](https://github.com/user-attachments/assets/f3aaf05c-32fc-453f-8468-8a170c3366ad)

Customer Email – IOP:

**Show Customers Without Open Items:** Displays customers who have no open items, with a balance of 0.00.

**Show Amounts in LCY:** Displays amounts in the local currency.

**View Customer IOS:** Allows previewing without sending.

**No.:** Enables filtering by customer number.

**Date Filter:** This field is mandatory, and the end date for viewing open items must be entered. BC automatically sets the start date, so only the end date needs to be specified.

**Preview & Close:** Allows previewing if the View Customer IOS checkbox is selected; otherwise, the IOP will be sent to the customer's configured email address.

# 🔶 FAM - Fixed Assets Management

## 🔹 FA History

Functionality enables tracking of Fixed assets location and responsible employee/customer changes. 
Functionality also includes report, with the purpose to verify where specific FA is/was or to whom it is/was assigned.

 **Fixed Asset Setup**

To enable FA history entries and therefore the following report, it is necessary to activate field _Enable FA History_ on the page Fixed Asset Setup.
1.	Open Fixed Asset Setup.
2.	Set field Enable FA History to enable posting of FA History Entries when Location or Responsible Employee is changed on Fixed Asset Card.

 **How to update information on FA Location Code - Responsible Employee - Responsible Customer on Fixed Asset Card**

For each fixed asset, you must set up a card, containing information about the asset. If you want to log changes that are made on Fixed Asset, you should check the steps below.
1.	Open Fixed Asset Card.
2.	Enter or change a value in the field FA Location Code - Responsible Employee - Responsible Customer. The program shows a message to assign a change to Fixed Asset. By choosing an option "Yes", FA Location Code - Responsible Employee - Responsible Customer is changed/entered. The program automatically creates a new entry in FA History table with all related data.
3.	The program also shows a message to print FA Assignment/Discharge. This report can be printed by choosing a button Preview.
4.	You can check new entries by choosing History Entries on button History on Navigate Tab.

 **Print FA Assignment/Discharge Report**

If you want to print changes about FA Location Code, Responsible Employee or Responsible Customer, you can do that any time.

1. Open Fixed Asset card.
1.	Go to _Report_ tab and find/print FA Assignment/Discharge report.
2.	This report can be filtered by FA History entry:
-	Type: Location, Employee, Customer
-	Additional filters: Date, Old value, New value, Entry no…

 **How to check FA history entries**

FA history enabling provides that all the changes of Location, Customer or Employee are recorder and available through FA History entries. 
1.	Go to search option and type FA history entries 
2.	Entries will enlist by No., Type, FA No., Old value, New value, Creation date and some extra information.

 **How to print FA history report:**

FA history entries can be analysed through FA history report. 
1.	Find and open FA history report
2.	_Group by_: Location, Responsible employee, Responsible customer
3.	_As of date_: type the date after the changes are made in order to get information
4.	_Filter: FA history entry_
-	You can choose between FA No., Creation date, Type, New value, Old value


## 🔹 FA Preparation posting type

Analytical record of fixed assets is extended by additional setting and extension for fixed assets that are not yet being active and in use. These fixed assets should be posted through separate account for FA in preparation, _Preparation account_.
 
 **How to set up FA posting groups:**


To set up and use this functionality, it is necessary to update information within FA posting groups. Therefore, new Preparation account is to be defined in the same column name. 

1.	Go to FA posting groups. Write down the Preparation account in the column Preparation
2.	As a result, if selected on Purchase documents, among with Acquisition cost, posting will go through Preparation account instead of Acquisition cost account

**How to choose Preparation on Purchase documents:**

As previously mentioned, it is necessary to post FA purchase differently if your fixed asset is not planned for immediate activation and usage.

1. On the Purchase order lines, FA posting type is to be Acquisition cost
2. Next step is to find column FA preparation and check in order to activate new posting functionality

 **How to activate FA:**

1.	For FA activation go to FA list, select the FA for activation and choose button “_Activate Fixed asset_” on the Action ribbon
2.	The same action is possible within FA card through Actions – “_Activate Fixed asset_”
3.	This posting creates two FA/GL journal lines, for each fixed asset and two FA and G/L entries accordingly. This amount transfers from FA preparation account to FA Acquisition account, and FA is ready in use

## 🔹 FA Details 

Functionality is enabled for overview and analyses of Fixed assets posting transactions types and dates such as: preparation, activation, depreciation, acquisition cost, maintenance, insurance.
1.	Open Fixed asset details report and set filters:

2. _Options_:
-	_Depreciation book_: choose entries to print
-	_New page per asset_: check if yes
-	_Include reversed entries_: check for reversed entries in report
-	_Starting date, Ending date_: enter to define period for your report

3. _FA filters_: 
-	_No_: if you want to choose one, or a few fixed assets
-	_FA_ class code: FA group listed by class code
-	_FA subclass code_: FA group listed by subclass code
-	_Budgeted asset_: choose whether to show budgeted fixed assets

Some of the additional filters to use for your report optimisation are _Acquisition date, FA posting group, FA posting date filter, Location code, Under maintenance etc_.

The report can be printed, reviewed, or sent to pdf, Word or Excel format for further analyses.

## 🔹 Set depreciation on FA classes and subclasses

**FA classes depreciation setup**

Our feature provides with possibility to define depreciation book, method and percentage by each FA class and subclass. It makes it easier to fill in all necessary information regarding depreciation by only choosing the right class/subclass, instead of filling out each FA detail card separately. 

Every company can define FA subclasses in accordance to their particular classification and this functionality will provide simple and easy set up of depreciation types and percentages, set in advance for each particular sublass.

In addition, by local law and regulations, companies are obliged to keep records on tax depreciation book. In that case, you can easily set up classes for tax book along with percentages and by doing so, define in advance important information for this separate depreciation record.


1.	**Search for **FA classes****: here you can define different classes and depreciation percentages for tax depreciation book. By selecting the class when you create new FA on card, it will automatically set up tax depreciation details
2.	**Search for FA subclasess**: with subclasses there is a possibility to set equal depreciation method and percentage for different FA sublasses within the company. 
There by selecting the subclass, you automatically define depreciation details for your fixed asset

# 🔶 DCA - Debit Credit Amounts

## 🔹 Change debit credit side

This functionality allows you to change posting side of transactions.
It is provided to change in Customer ledger entries, Vendor ledger entries, Bank account ledger entries and FA ledger entries.

### ▪️ **How to change debit credit side:**

1. Go to G/L ledger entries
2. Choose entry you want to change
3. Go to Actions - Functions - Change debit/credit
4. It will automatically change side of your entry.

_Example:_

1. Find posted purchase invoice
2. Choose entries to change side, for example vendor ledger entry
3. Check if it is adjusted in Vendor ledger entries

## 🔹 Red reversal posting

Sometimes a user wants to _Undo_ shipment or a receipt. In these cases, it is more suitable to post this undo as **red reversal**, causing opposite sign transaction on the same side, instead of making new net change entry on the related account.

**General Ledger Setup**

To use this functionality, you need to set up some fields on table General Ledger Setup.

1.	Open General Ledger Setup.
2.	On field Show Amounts on General tab choose the option All Amounts.

To simplify, in a standard transaction posting, take Purchase credit memo as an example. Without this option, posting entries would show:

|**G/L account**| **Debit amount** |  **Credit amount**|
|--|--|--|
| 53100 | -100,00 |  -|
|43500| 100,00 | -|

If you choose and activate _Correction_ on the Purchase credit memo general tab, posting will change:

|**G/L account**| **Debit amount** |  **Credit amount**|
|--|--|--|
| 53100 | -100,00 |  -|
| 43500 | - |-100,00  |

It posts correction of vendor balance account on the same credit side, with minus as an opposite sign of the original invoicing posting.

_Note_: In this example assumption is that our cost account 53100 has already set up posting only on debit side, as cost account usually have. 

**Example with inventories**

The same functionality will correct posting on the same side, without creating new net change.
Bellow you will find the example for Purchase credit memo.

_Purchase credit memo (inventories)_

|**Account number**|  **Debit amount**| **Credit amount** |
|--|--|--|
| 43500 | - | -1200 |
|27000|-200|-|
|13200|-|1000|
|13009|1000|
|13000|-1000|-|

_13200 - Inventory account;
13009 - Inventory adjustment account;
13000 - Purchase account_

## 🔹 "One-side"-posting

### ▪️ **How To Post G/L Accounts only on Debit or Credit Amount**

Most financial transactions are posted to the general ledger as they are entered on documents or journals. For example, if the amount is entered in the journal window as Debit Amount than the amount is posted on Debit Amount in General Ledger Entry. 

For some accounts, there is a need to post the amount only on one side, for example, a Credit amount. For these cases, we can set posting only for a certain side on G/L Account Card.

**General Ledger Setup**

To enable functionality, you need to set some fields on table General Ledger Setup.
1.	Open General Ledger Setup
2.	Go to General tab
3.	Find field Show amounts and select _All amounts_

As a result, both credit and debit side will show on different ledger entries: _G/L Entries Preview, General Ledger Entries, Apply Customer Entries, Apply Vendor Entries, Bank Account Ledger Entries, FA Ledger Entries, FA Error Ledger Entries, Fixed Asset G/L Journal, Fixed Asset Journal, Recurring Fixed Asset Journal, Maintenance Ledger Entries, Chart of Accounts (Analysis View), Chart of Accounts (G/L), G/L Entries Dim. Overview Matrix_

**Set up default posting on G/L Account Card**

Before posting general ledger entries, you should prepare setup on G/L Account Card.
1.	Open G/L Account Card
2.	Go to General tab
3.	Choose Debit/Credit from options:

- **Both**:	Posting of all general ledger entries as they are entered on General Journal

- **Debit**:	Posting all general ledger entries only in Debit Amount side

- **Credit**:	Posting all general ledger entries only in Credit Amount side

### ▪️ **I** **Post Journal**

Let’s set up one example by choosing G/L account that has a set up to post only on debit side. Our example G/L account will be 51201.

1.	Open General Journal.
2.	Enter G/L Account, that has setup for Debit posting
3.	Enter the Credit Amount
4.	Enter the G/L Balance Account
5.	Choose Post action

| **G/L Account** |  **Debit Amount**|  **Credit Amount**|  **G/L Balance Account**|
|--|--|--|--|
|51201	  |-	 | 100,00	 |70000  |

**Check Ledger Entries**

1.	Open General Ledger Entries.
2.	Check if the amount is posted on Debit Amount (as a negative amount), which was set on G/L Account Card as default posting.

|**G/L Account**  | **Debit Amount** | **Credit Amount** |
|--|--|--|
|  51201| -100,00|-|
| 70000 | 100,00 |- |


### ▪️ **II Posting Sales Credit Memo**

If your Sales credit memo account is set to have posting on credit side, that will create the following situation: 

1.	Open Sales credit memo and create a new document.
2.	Enter data about customer number, posting date, document date on General tab. Uncheck field Correction on General tab.
3.	Choose Copy document to select the posted invoice you want to reverse and all change if necessary needed data on Lines Tab.
4.	Post Sales Credit memo by choosing a post on the action.

**Check Posted Sales Credit Memo**

1.	Go to Posted Sales Credit Memo. Open document.
2.	Choose button Navigate and open General Ledger Entries.
3.	Amounts are posted on Credit Amount (as a negative amount), as defined in G/L Account Card defined for sales credit memo postings

|**G/L account**  |**Debit amount**  |**Credit amount**  |
|--|--|--|
|61400  |  -| -100,00 |
| 20400 |  -|  100,00|


### ▪️ **III Posting Purchase Credit Memo**

If your Purchase credit memo account is set to have posting only on debit side, that will create the following situation: 

1.	Open a Purchase credit memo and create a new document.
2.	Enter data about vendor number, posting date, document date on General Tab. Uncheck field Correction on General Tab.
3.	Choose G/L Account that is set as Debit posting and all needed data on Lines Tab.
4.	Post Purchase credit memo by choosing a post on the action.

**Check Posted Purchase Credit Memo**

1.	Go to Posted Purchase Credit Memo. Open document.
2.	Choose button Navigate and open General Ledger Entries.
3.	Amounts are posted on Debit Amount (as a negative amount), as defined in G/L Account Card.


**G/L account**| **Debit side** |  **Credit side**|
|--|--|--|
|53100| -100,00 | - |
| 43500 | 100,00 |  -|

# 🔶 VAT - VAT Management

## 🔹 VAT Book Groups

 VAT Book Groups
In order to be able to define the lines of a VAT reporting form, it is necessary to define VAT Book Groups. 

In one VAT Book Group, all [VAT identifiers](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-vat-identifiers) belonging to that VAT Book Group are defined.

 VAT Book Groups Setup
1. In quick search type _VAT Book

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-940d982d-819a-4b52-b41c-e007faf39ae4.png)

2. Enter: Code, Book Link Code, Description
4. In a field _Group Type_ choose _VAT entries_ if VAT data is to be entered or _Total_ if the entered data are to be calculated
5. In the field _Totaling_ enter the range of VAT Book Groups to be calculated if the _Group Type_ is Total (choose from list ". . .") or leave blank if the _Group Type_ is VAT entries.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-4930109e-0b6a-492a-b65f-74b227154961.png)
VAT Book Groups Identifiers

When the lines of a VAT Book Groups are defined, it is necessary to state the VAT Book Groups Identifiers belonging to that group for each row:

1. Select certain line
2. Choose _VAT Identifiers_
3. Select from the list the [VAT Identifiers](https://github.com/NPSBeograd/NPS-Support/wiki/Localization-features-(Serbia)#-vat-identifiers) required

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-168f1636-840c-4142-96cd-f56f107e4374.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-bdf237d2-8324-4dee-a47d-3d7e70c80159.png)

## 🔹 VAT Identifiers 

VAT Identifiers

This topic describes the posting of VAT Identifier when posting VAT entries for a certain combination of VAT Product Posting Group and VAT Business Posting Group from VAT Posting Setup that is entered on an unposted document to VAT Entries.

In order for the amount of VAT to be correctly displayed in a certain VAT book, it is necessary to create the corresponding VAT identifiers. They will be listed later in the VAT identifier field when creating and setting up a VAT book. For easier connection, the Identifier should have the same code as the field in the POPDV form.

VAT Identifiers Setup:
1.	In quick search type _VAT Identifiers_
2.	Choose _New_ 
3.	Enter _Code_ and _Description_

**![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-dcf0b3c0-a784-442f-bdfc-27a85153784c.png)**

## 🔹 VAT Books

 VAT Books
In accordance with the valid legal regulations related to VAT, in Serbia, there is an obligation to keep appropriate VAT records. In order for the VAT to be adequately calculated and reported, the functionality of the VAT book has been created, which users can adjust themselves for the necessary reports such as KUF, KIF, POPDV ... 
VAT Books Setup

To access the setting of VAT books, type VAT books in the quick search

POPDV 

Books should be defined so that each unit within the POPDV form makes one VAT book. 

For each VAT book, it is necessary to set:
 - column names, 
- VAT book groups and identifiers, 
- set amount displays, 
- export tags in XML. 

1. Click _New_ to create a new book
2. Enter the VAT book code (1,2,3… 11) in the code field 
3. In the _Description_ field enter the name of that book. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-3212c8d2-05f9-404f-92e8-bef9bdd9c507.png)

After entering the new VAT book, as one unit of the POPDV form, it is necessary to set the appropriate columns:

Go to process->Column Name Setup

1. Click New to create a new line

2. Enter Column No. and Description

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-136cbf7a-fe9b-4e52-ba92-bce05ed37649.png)

After adjusting the columns, the lines of the form are adjusted. This is done through _[VAT Book Groups](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/136/VAT-Book-Groups)_. Each line of the POPDV form should be defined as one group within the VAT book.

Finally, it is necessary to define a formula for adding the amount:
1. Go to Process->VAT Book Setup
2. Clicking on the field defines the amount to be calculated in that field. Offered options:
- Operator 1 - Sign for the amount to be displayed in the Value 1 column. It contains two options (- and +). Depending on whether it is purchase or sales VAT.
- Value 1 - Clicking the arrow in this field opens a list of options that contains:
- [ ] Base Amount
- [ ] VAT Amount
- [ ] Amount Inc. VAT
- [ ] Base Amount (retro)
- [ ] Unrealized Base
- [ ] Unrealized Amount
- [ ] Unrealized Amount Inc. VAT
- [ ] VAT Retro
- [ ] Amount Inc. VAT (retro)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-1a44e258-cec4-40d9-b558-87c1fdc8830a.png)

Once the POPDV form has been set up, a report review can be run:
1. Go to VAT Books-> Reportrs-> VAT Calculation Details
2. Enter the date filter (for example 010120..310120)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-70471f2f-5aa4-4718-b4af-88cb5e4a246e.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-16245974-c1d5-49d3-85f9-7991a44bd9ae.png)

## 🔹 Postponed VAT in Sales and Procurement

The Postponed VAT feature is used every time the VAT amount is to be suspended as it is not possible to settle it at a given time. In case when posting purchase invoice is in one accounting period and VAT is in another, it is necessary to postpone the deduction of the VAT amount. 

Postponed VAT is used in sales and purchases.

SALES

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a3005659-4074-42de-a06f-cb32843dde3c.png)

PURCHASE

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-87315732-e9ab-4262-a526-b2f5e34af210.png)

Post Purchase or Sales Invoice
1.	Open Purchase or Sales Invoices and create a new document.
2.	Enter data about vendor number, posting date, document date on General Tab.
3.	Field VAT Date on General Tab must be empty, then description in field Postponed Vat on General Tab will be „Postponed 
VAT“

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e16de340-b172-4617-a609-d40e5df89fad.png)

* Check General Ledger Entries for posted Purchase or Sales Invoice. VAT Amount is posted on the Purchase or Sales Postponed VAT Account.

PURCHASE

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a68a7591-8eda-41b5-94f8-bbd6da901320.png)

SALES

* Check VAT Entries for posted Purchase Invoice.

|VAT Bus. Posting Group| Posting Date | Document Type |  Type|Base  | Amount |Unrealized Amount  |Unrealized Base |
|--|--|--|--|--|--|--|--|
|DDOM|  13.07.2020| Invoice | Purchase | 0,00 |0,00  |1.000,00  |5.000,00  |

Realize postponed VAT on Posted Purchase Invoice
1.	Go to Posted Purchase Invoices. Open document.
2.	Choose Navigate->Invoice->Functions->Post Postponed VAT and enter VAT Date that should be posted for the Purchase Invoice.
3.	Choose button OK to post realization of VAT to VAT Entries and to General Ledger Entries.

Check General Ledger Entries that are posted on realized VAT Date.

|G/L Account No.|Debit Amount  |Credit Amount  |Posting Date  |
|--|--|--|--|
|43500  |0,00  |6.000,00  |13.07.2020  |
|28990  |1.000,00  |0,00  |13.07.2020  |
|28990  |0,00  |1.000,00  |13.07.2020  |
|27000  |1.000,00  |0,00  |15.07.2020  |
|10000  |5.000,00  |0,00  |15.07.2020  |

VAT Entries must be posted on realized VAT Date

|VAT Bus. Posting Group| Posting Date | Document Type |  Type|Base  | Amount |Unrealized Amount  |Unrealized Base |
|--|--|--|--|--|--|--|--|
|DDOM|  13.07.2020| Invoice | Purchase | 0,00 |0,00  |1.000,00  |5.000,00  |
|DDOM|  15.07.2020| Invoice | Purchase | 5.000,00 |1.000,00  |0,00  |0,00  |
 Correct postponed VAT
1.	Go to posted Purchase invoice
2.	Choose Navigation->Invoice->Functions->Correct postponed VAT
3.	Enter VAT Date that should be corrected
4.	Choose button OK to post VAT Entries and General Ledger Entries.

Check General Ledger Entries that are posted on realized VAT Date.

VAT Entries must be posted on corrected VAT Date.Additional VAT Entry is created but original entry is updated with Remaining Corrected Base and Remaining Corrected Amount.

## 🔹 Setup and Posting of Service Documents with Postponed VAT

The setup is the same as in procurement and sales. It is necessary to assign the Sales VAT Unreal. Account in the VAT posting setup. This ensures that when creating a service invoice or service credit memo, if we remove the date from the document header, the VAT is posted to Postponed VAT.

![image](https://github.com/user-attachments/assets/851cdd3b-df46-4c26-a2b5-12730cdf1bf8)

Service Invoice

![image](https://github.com/user-attachments/assets/299c0295-fc48-464b-9115-b9a57c8b8ad3)

Service Credit Memo

![image](https://github.com/user-attachments/assets/4cafea2b-1b22-4ffb-8d08-8823fd0acc28)

When you want to realize a posted service invoice or a posted service credit memo, the function **Post Realized VAT** is selected.

![image](https://github.com/user-attachments/assets/02414b7c-b753-4ac3-b8a3-2b9765720483)

![image](https://github.com/user-attachments/assets/95a94d67-1a85-4414-a570-07ea3e8f07fd)

If a correction of the realization is necessary, the function **Correct Realized VAT** is used from the posted documents. This will reverse the entries that realized the VAT, and the VAT will once again be unrealized.

## 🔹 Reverse Charge VAT

Reverse Charge Vat applies to some purchases from abroad. Purchases will be calculated according to Reverse Charge VAT, which is defined by the VAT Law.

For posting Reverse Charge Vat you need VAT posting Setup. Enter in the search bar VAT posting Setup.

Following fields need to be set:

•	VAT Business Posting Group

•	VAT Prod. Posting Group

•	VAT Calculation Type

•	VAT %

•	VAT Identifier

•	VAT % (retrograde)

•	Reverse Chrg. VAT Acc.

•	Purchase VAT Account

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5d7e96ba-c28e-4f7a-8f67-1a60bcd4204c.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-cbb0f3e6-4ace-410a-8c38-4bed800e17d7.png)

When you make this setup, you can post a purchase invoice. Two VAT entries will be created in the general ledger.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-4c743804-ed04-4c99-9872-3013ea67cfd9.png)

## 🔹 Reverse Charge VAT - LCY

# 🔶 RVE - Reverse

## 🔹 Reverse orders

### ▪️ **How to set up reverse order functionality:**
1.	First step is to set Locations for source type – Vendor, Customer or Employee. Search Locations and add a new one.
The field „Location for outside goods“ is to be set with the value of source type and „Use as transit location“ needs to be checked. 
2.	It is necessary to adjust _Inventory posting setup_. New locations/items combination is to be created fot posting items you want to enable transfering from/to.

_Example_: If our location is for Employees, and we want to transfer Minor assets, this item posting group has to be defined as in correlation with Employees location

|Location code  |  Inventories posting group |Inventory account  |
|--|--|--|
|  EMPL_LOC|Minor assets  | 10100 |

### ▪️ **How to create Reverse order:**

Go to search and find Reverse order list and select _New_. There is a set of fields to enter data:

1. 	_No_: revers order number
1. 	_Transfer-from code_: specifies the code of the location items are transfered from
1. 	_Transfer-to code_: specifies the code of the location items are transferred to after items is returned from source type(employee, customer or vendor).  
1. _In-transit code_: specifies the transit location where the item is located by the assignment, according to source type, this location correlates with the source type.

By choosing In-transit code, the field source type is automatically filled in.
Next step is to choose source no – employee, vendor or customer number. 

5. 	_Source type_: It will be employee, customer or vendor
1. 	_Source no_: Choose employee, customer or vendor number
1. _General business posting group:_ choose business posting group for reverse orders
1. _Posting date_: the date when item release is posted
_Return date_: the date when item is expected to be returned from employee, customer or vendor

With reverse order header completed, next is to add items for transfer in Reverse lines tab:  

1. _Item no_.: choose item
1. _Quantity_: choose quantity
1. _Unit of measure code_: write in unit of measure code 

_Note_: When assigning item with tracing by lot or serial number, it is necessary to fill in tracing lines (_Lines – Item tracking lines – shipment)_

### ▪️ **Releasing items – posted reverse shipment:**
After you have assigned items to specific source type and location accordingly, the next step is posting on path _Process – Post – Ship._

It will create posted reverse shipment, assigning this item to the source type. The following status change changes _to_ _Released_ and field _Quantity shipped_ is changed in Reverse lines. 

With posted shipment reverse, two item ledger entries are posted:
1. Taking off quantity from _Transfer-from_ location
1. "Placing" that quantity in _In-transit_ location

Posted reverse shipment can be found from reverse order, through menu _Navigate – Documents – Shipments_ and it is possible to print out the document.

### ▪️ **Return of items – posted reverse receipt**
When the source type (customer, employee or vendor) returns the item, it is necessary to post reverse receipt and return items to original _From-to_ location. The steps for this action are from _Reverse order – Process – Post - Receive_.

As a result, our reverse order is being deleted, since the process circle is completed, and we have two additional item ledger entries showing:
1. The quantity of items returned from source type _In-transit_ location
1. "Placing" this quantity to initial _Transfer-from_ location.
There is an option to print _Posted reverse receipts_, accordingly. 

## 🔹 Undo Shipment

From the Posted Reverse Shipments list, you can reverse the delivery of items associated with a specific reverse order. By selecting a reverse shipment from the list, you will open the corresponding posted shipment, where you can use the Undo Shipment action to cancel the delivery, as shown in the image below.

![image](https://github.com/user-attachments/assets/a45f1642-e1f7-44b4-8bab-c25a39307bb2)

![image](https://github.com/user-attachments/assets/de0d9375-80ed-4b15-8556-6f9ff07406f6)

![image](https://github.com/user-attachments/assets/f66e0e9d-a008-4860-a82f-eb08935e7ae9)

It is not possible to undo the shipment for a reverse order if a receipt has been posted for the same reverse order after the shipment. The undo shipment action is only available before the receipt is posted. The system will display an error, as shown in the image below.

![image](https://github.com/user-attachments/assets/59e5ebd8-1f02-47b5-8bbe-84cf63b6df88)

Item ledger entries – The undo action is highlighted in red, showing that the quantity has been returned to the original warehouse.

![image](https://github.com/user-attachments/assets/5a468ace-55e6-43a0-aa32-178c6a5aedb5)


## 🔹 Inventory reverse preview

In every moment, there is possibility to check items location (source type) according to reverse assignment/discharge. There is a report called _Inventory reverse review_.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-c465c6a1-1ff5-4964-8a74-cf42b9228a0b.png)

1. Search for this report and choose filters:
1. _Options–Print details_: choose "Yes" if needed to print even posted shipment/receipt reverse numbers and lines. If not, it will only show item quantity assigned with the source type
1. _No_.: number of posted reverse shipment
1. _Source type_: Employee, Customer or Vendor
1. _Location code_: choose one of the locations, for employees, customers or vendors
1. _Item no._: if we want to check for the reverse order details for particular item no.
1. _Posting date_: it is possible to filter by posting date

Among all filters, Location code is obligatory for report processing. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-af90079f-1c2d-4349-8b76-7bcbf8ebfbe3.png) 

As usual, there is an option to Send to, Print or Preview the report.

# 🔶 DPS - Double-Posting

## 🔹 Direct double posting on account

Double posting should be active if one transaction (ex. Cost of materials) is to be recorded both on class 5 and class 9, by defining two additional accounts: _Double posting – account and Double posting – balance account_.

In cases similar to this one, when one additional cost account is required, it is easy to define two additional double posting accounts (Double posting-account and Double posting-balance account). As a result, we will have regular G/L entries and additionally, class 9 entries. 
1.	Go to Chart of accounts and find Account number for double-posting.  Edit Account card, and on the _Posting tab_ activate _Double posting_ option 
2.	Define _Double posting – account_ and _Double posting – balance account_

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-9a1c3627-08d0-407b-869f-df3f11a66803.png)

## 🔹 Double posting through dimension group values

Double posting accounts can depend on a dimension (Cost centre department or any other dimension). 

You can select dimensions to be obligatory for double posting and to set up dimension groups codes for dimensions selected for double posting. Groups are related to dimension values. 
Needed is to define specific accounts for double posting (class 9) for each dimension group code (warehouse, purchase, sales etc).

If, for example, dimension for obligatory double posting was Cost centre dimension, as a result of this setting every posting on cost accounts brings related posting on debit side of class 9, depending on dimension group value for Cost centre that is used on a document. 

With dimension group value selection, we practically pre-define posting result, meaning to which account will our transaction double-post after we select certain group dimension value.
It is necessary to adjust dimension settings in order to respect this dependence. 

1.	Go to Dimensions and select dimensions for obligatory double-posting
2.	Next search for _Dimensions_ page, select _Dimension – Dimension values_ from the ribbon, for dimensions previously selected for double posting
3.	New page with dimension values will open. On the page, define _Group dimension codes_
4.	Go to G/L account card – _Navigation – Double posting setup_ and write down account numbers for each group dimension codes 

_Note_: For cost accounts, it is necessary to set dimension posting as required for cost centre.

# 🔶 DCT - Document Subtypes

## 🔹 Purchase document subtype

Here is the example with new Purchase document subtype for transactions of return of goods sold. According to specific VAT regulation, in a certain situations this return is to be considered as new outgoing net change and requires new VAT settings. 

Therefore, new VAT business posting group is POVDOBIZFA, set up to post this return through outgoing VAT account for sales (470001), instead of incoming account(270001). It is necessary to enter this account in Purchase VAT account field.

Also, there is a new Posting no.series created for this transaction type, PKFPOVDOB.

|  **Code**| **Description** |**Doc.type**  |**VAT gen.buss.post.gr.**  |**Posting no.series(Purchase hdr)**  |
|--|--|--|--|--|
| POVDOBIZFA |Povrat dobavljacu izl.fakt. izl.pdv  |Credit memo|POVDOBIZFA|PKFPOVDOB|

If we select this new Purchase document subtype code, in Purchase credit memo General tab, posting result would look like in the table below:

|**G/L account**|  **Debit amount**| **Credit amount** |
|--|--|--|
| 96000 |  -| 1000,00 |
|10009|1000,00|-|
|10000|-|1000,00|
|470001|-|200,00|
|43500|1200,00|-|
|96000|600,00|-|
|10009|-|600,00|

## 🔹 Sales document subtype

In our example, there is a new sales document subtype for items in use to test new machine. 

|  **Code**| **Description** | **Doc.type** |**Gen.buss.post.gr.**  |  **VAT buss.post.gr.**| **Payment method code**| **Post.no.series** |
|--|--|--|--|--|--|--|
| POTZTPM | Items expenditure for new machines testing | Invoice | POTZTPM | PRESKPDVV | POZTPM| PFKRAS|

Defined sales account for this combination is set to be 62106 (_Revenues from activating products to test the operation of a new machine_). 

VAT buss. post. group is PRESKPDV – VAT is defined to be 0% and new posting no. series is PKFRAS.

New payment method code is created as POTZPM, with Balance account type set to be _G/L cost account_ 511400 (_Spent products for testing new machine_). Here we want to post this transaction as an expenditure, since the revenue will be equal to our expenses and to "close" customer balance with posting the transaction. You can create customer for internal purposes to post similar transactions.  

As we post our invoice and choose subtype POTZPM in general tab on our sales invoice document, we get G/L entries from the table below:

|**G/L account**|**Debit amount**  |**Credit amount**  |
|--|--|--|
| 96000 |  -| 10000,00 |
| 98000 | 10000,00 | - |
| 62106 |  -|10000,00 |
| 20400 | 10000,00 | - |
| 511400 | 10000,00 |  -|
| 20400 | - | 10000,00 |

# 🔶 PPE - Prepayment

## 🔹 **Purchase prepayment credit memo**

If there has been a mistake with posted Prepayment invoice, it can be reversed with credit memo documents, Sales credit memo for Sales prepayment invoices and Purchase credit memo for Purchase prepayment invoice.

The process is similar, here is to be explained on Vendor prepayment example.

**How to undo posted Purchase prepayment invoice**

1.	Open new Purchase credit memo document
2.	Enter Vendor no, date, document no,  and G/L account for Prepayment VAT account in document line (27200) and type 1 in Quantity column field
3.	On tab General, choose Applies - to Doc. Type (payment, invoices...) and Applies-to Doc. No.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b848ff1c-9c52-4113-a29d-a1d2fb1b2290.png)

4.   Go to Invoice Details tab, check Prepayment “yes” and choose prepayment no.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5436608e-93ea-40c5-8415-e44018bd11b4.png)

5.   Post Purchase credit memo; as a result, prepayment invoice will be reversed and linked to purchase credit memo

## 🔹 Purchase prepayments

The settings are similar to sales prepayment, only with different accounts and posting groups.

**Purchase prepayment settings**

1.	Go to Purchase & Payables setup
2.	_Check advance prepayment before posting_: activate this option of you want the system to recognize before posting if prepayment  % is defined on Sales document lines is actually paid/connected to sales order/invoice

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-ae96ed13-2dd0-416a-ae9c-a81dceb00830.png)

3.	On Numbering tab, set series nos. for Prepayment purchase invoices and Prepayment purchase credit memos

**Vendor posting groups setup**

It is necessary to create Prepayment posting group and Prepayment invoice posting group for purchase and to combine them with standard vendor posting groups expected to send prepayments to. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-52b72354-4134-405f-b1d6-f04cf5217570.png)

**VAT posting group settings**

It is required to set up new VAT product posting group and VAT sales account for prepayments and to create relations with vendor posting groups.

VAT product posting group needs to be set with, there is an example with domestic vendor:

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e9248306-9422-4934-8d2d-4021e15fc2b0.png)

**Purchase prepayment posting**

Purchase prepayments are posted through bank statement. 
Within Payment journal lines, there is a field to mark payment as a prepayment. With that field and selected Vendor/vendor posting group combination, prepayment will post as previously defined through vendor posting groups settings. 

After prepayment posting, next step is to create and post purchase prepayment invoice, to show VAT amount within the prepayment. 
This can be done through Purchase order or purchase invoice documents.

**Create prepayment invoice through Purchase invoice:**

1.	Open new purchase invoice document
2.	Fill in General tab fields as usual
3.	Go to purchase invoice lines and type Purchase prepayment VAT account (from this example it will be 27200)
4.	Go to Invoice detailes tab, check Prepayment “yes” and choose prepayment no. This will automatically fill in amount without VAT filed in purchase invoice line

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-eb5ee381-76d3-4a15-a8c9-e595176b678d.png)

5.	Post the document and check for G/L entries

**Create final purchase invoice**
1.	Open Purchase orders/Purchase invoices list and create a new one
3.	Fill in standard General tab fields and document lines
4.	On tab _Actions – Functions – Apply entries_
5.	Choose payment you want to apply invoice with and go to _Process – Set applies to ID_

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-6cf1d83e-f92a-4fbd-bcf5-1582515251fc.png)

6.	Post Purchase order/Invoice
7.	Check Vendor ledger entries

## 🔹 Sales prepayments

### ▪️ **Sales prepayment settings**

1.	Go to _Sales & Receivables setup_
2.	On Numbering tab, set series nos. for Prepayment invoices and Prepayment credit memos

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5654040e-e662-4ae3-b3d7-98e2ee7e1b15.png)

**Customer posting groups setup**

Type in the search bar Customer posting groups.
 It is necessary to create _Prepayment posting group_ and _Prepayment invoice posting group_ and to combine them with standard posting groups expected to receive prepayments from. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-be8870e9-a3bc-42c9-9d75-4640bd4a3996.png)
		
**VAT posting group settings**

It is required to set up new _VAT product posting group_ and _VAT sales account_ for prepayments and to create relations with customer posting groups.

VAT product posting group needs to be set with:

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-2b07f3a1-4253-4cec-856a-c65468e68266.png)
	
**Prepayment posting**

Sales and purchase prepayments are posted through bank statement. 
Within Payment journal lines, there is a field to mark payment as a prepayment. With that field and selected Customer/customer posting group combination, prepayment will post as previously defined through customer posting groups settings. 

After prepayment posting, next step is to create and post prepayment invoice. 
This can be done through Sales order or Sales invoice documents. 

**Create prepayment invoice through Sales invoice:**

1.	Open new sales invoice document
2.	Fill in General tab fields as usual
3.	Go to sales invoice lines and type Sales prepayment VAT account (from this example it will be 47200)
4.	Go to Invoice Details tab, check Prepayment “_yes_” and choose prepayment no. This will automatically fill in _Amount without VAT_ field in Sales invoice line.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-76e0eaa0-2cd0-4147-baf2-2e08a0f70513.png)
 
5.	Post the document and check for G/L entries

**Create final sales invoice**

1.	Open Sales orders/Sales invoices list and create a new one
2.	Fill in standard General tab fields and document lines
3.	On tab _Actions – Functions – Apply entries_
4.	Choose payment you want to apply invoice with and go to New – Set applies-to ID

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b82b1206-81e8-48db-bb1b-1fea0d075c74.png)

5.	Go back to original document and Post Sales order/Invoice
6.	Check Customer ledger entries

#  🔶 Posting Description

The Posting Description function allows users to see a selected description on general ledger entries that they have configured themselves. This means you can add specific descriptions or explanations to the posted entries tailored to your accounting needs or requirements. This feature is useful for more detailed transaction tracking and better understanding of the purpose of entries in the general ledger.
The functionality is enabled for Sales, Purchase, and Service modules. The documents supported by this function are as follows:

Sale:
1. Sales Blanket Order   
2. Sales Order
3. Sales Quote
4. Sales Invoice
5. Sales Return Order
6. Sales Credit Memo

Purchase:
1. Purchase Blanket Order
2. Purchase Order
3. Purchase Quote
4. Purchase Invoice
5. Purchase Return Order
6. Purchase Credit Memo

Service:
1. Service Quotes
2. Service Order
3. Service Invoices
4. Service Credit Memo

It is possible to create multiple codes for posting descriptions. The setup is done on the Posting Description page, where descriptions for purchases, sales, and services are defined. To access the page, enter Posting Description in the search field. Clicking on New will open a new row for data entry.

![image](https://github.com/user-attachments/assets/0c9d0e39-bdc7-40b5-8882-ee917df5f25a)

![image](https://github.com/user-attachments/assets/a0391f8c-a8fd-4d26-bf23-a0029ae5eaa4)

It is necessary to enter a Code, Description, Type (Sales, Purchase, Service), and Posting Description Formula. The Type is selected from a dropdown list, as shown in the image.

![image](https://github.com/user-attachments/assets/3e7ae83f-33bc-486f-a19a-35969d78fee9)

The posting description formula is created by clicking the three dots, as shown in the image. A new page will open, where you select the New option.

![image](https://github.com/user-attachments/assets/b5a7f68e-552f-444a-9be0-c2658cc11a57)

![image](https://github.com/user-attachments/assets/500adb25-dbbc-4aff-b6a9-1731fd1a9b9b)

By clicking New, a new line is added with a line number and a type, which can be one of the following:

Caption – displays only the name of the selected field.

Value – displays the content (data) of the selected field.

Constant – displays text manually entered by the user, which will always appear in the posting description.

These options allow for flexible creation of posting descriptions based on user needs. They can also be combined.

![image](https://github.com/user-attachments/assets/289e8733-176c-4279-a13c-6d87e8ac4986)

The field name is selected by clicking the three dots, which opens a page for field lookup. On this page, you can choose the field to be used in the posting description, depending on the selected display type (Caption or Value).

![image](https://github.com/user-attachments/assets/64e20d49-ef53-4b95-a22d-aa7a230c039a)

![image](https://github.com/user-attachments/assets/023c037f-f5ed-4de6-8fbc-8772453d221b)

Once the posting description codes are defined, the next step is to enter them in the Posting Description Code field on the following pages:

1. Sales & Receivables Setup

2. Purchases & Payables Setup

3. Service Management Setup

![image](https://github.com/user-attachments/assets/b9257b93-2005-43ad-bb2f-e033d4a35e68)

![image](https://github.com/user-attachments/assets/006a33ca-5d64-4da2-88c5-fb093d055bee)

#  🔶 Cash-Desk

##  🔹 Cash desk settings

The path is as follows:

1.	Type in search (ALT+Q) _General Ledger Setup_/(Cash desk tab) and set _Cash Desk Account Nos._ Also, there is an action to choose whether Cash desk report is mandatory or not. There is a possibility to enter default cash withdrawal and receipt limits
2.	Search for _Cash Desk Account list_ to create Cash desk account

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-f7961975-7d67-475f-93bc-b4118430ab48.png)

Opening a new Cash Desk card and linked Bank Account card requires entering a _posting group_, _no. series_ for payment journals, _no. series for cash reports and currency code_. 

When posting a cash register, there is an option of choosing the level of posting transactions. There are two levels of transaction posting:
1.	_Directly through the Cash report_
2.	_Posting through cash receipt and withdrawal journals_
 
**How to create cash desk account**

Go to _Cash desk account list_. In order for the Cash Desk to be active for further postings, it is necessary to initiate an function – _Create bank account (Name field)_. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-4c0091c5-bf97-4608-b58d-09f735199875.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-ff432302-1245-4649-86d9-770207fc8728.png)

Clicking on the three dots opens - Cash Desk Details

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-817208ab-2328-4627-aea0-eda82b63b3cd.png)

In the posting section on Cash Desk Card, fill in:

- Cash Posting Level

- Cash Order Receipt Nos.

- Cash Order Withdrawal Nos.

- Cash Desk Report Nos.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-0092cdf5-6a0a-4c12-972c-543130010d71.png)

The first step in posting cash is to open the Cash Reports

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a8d4e073-7983-4cd5-8095-8cb1f1b167b5.png)

When we receive NEW cash reports, the opening date must be filled.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-627a72d9-f9d9-4d16-bb87-5f2913c362cf.png)


## 🔹 Cash Receipt List

It is necessary to create a Cash Receipt List. Go to search bar and enter Cash Receipt List there and click on New.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-c0e8c6b5-31de-4956-adb6-f0f7b46ea470.png)

In journal line to enter the payment amount in the Cash Order
 
![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-1a500776-5b9b-4188-8d39-fe5f2fe492da.png)

In order to print the Receipt Cash payment, it is done on reports.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-310db746-0a20-4fe9-a4e3-7c3f2b47daea.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-0a2afc73-d2c6-43b3-bf7f-848f34d77b70.png)


## 🔹 Correction Select Lines and Reverse

It is necessary to create a new Cash Order, where the correction is made. Select lines gives us lines that you can choose. You choose what needs to be corrected.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-f0e3689c-21b1-4342-b210-e0ecaa7c54b0.png)

If you want to Revers the entire cash order, you do it on posted cash orders. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-841828b4-d42f-415e-937c-97a6dc10ef16.png)


## 🔹 Closed and Post Cash Report

After entering all transactions, it is necessary to change the status of the Cash Report to "closed".
When the Receipt/Withdrawal order is posted, the Chas Report can be closed.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e8d891d3-1461-4e1f-ab42-de4f8281a43a.png)

If some corrections are needed, the Chas Report can be reopen via the Reopen function. 

The Cash Report can be printed by clicking on the print function.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b7a2a681-4bcd-4b22-a81a-5a40d322a17f.png)

## 🔹 Cash Withdrawal List

Go to search bar and enter Cash Withdrawal List there and click on New.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-86e21d38-d123-4c40-99d8-a76110857977.png)

In journal line to enter the payment amount in the Cash Withdrawal.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-554f1139-eea7-4e7c-a473-7c949c8d2211.png)

In order to print the Cash Withdrawal, it is done on reports.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-d86be84e-0287-4723-b3e2-31dddfbb4388.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-79866de3-02f9-4931-8c01-2f14dbc85117.png)

When the receipt and withdrawal transactions are made, they can be seen on the Cash Report.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-26423b40-5280-49d2-9fd6-49f2b6a28de2.png)

# 🔶 Document Printout

## 🔹 Internal Invoice

Within the Posted Purchase Invoice, you can access the internal calculation, review it, forward, or print the internal calculation. This is facilitated through a request page that offers a selection of multiple options.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/3132ba3f-e40b-462c-aa64-612b01c2a128)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/c87ea75c-fb6c-45ab-af93-f9fc61b713fc)

## 🔹 Purchase Credit Memo

Within the Posted Purchase Credit Memo, you can review, forward, or print the document. This is facilitated through a request page that offers a selection of multiple options.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/360a538c-9e77-4182-897a-38616ebe112c)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/ec7fce9d-3b6e-4f58-a705-3da54142c888)

## 🔹 Purchase Receipt

Within the Posted Purchase Receipt, you can review, forward, or print the document. This is facilitated through a request page that offers a selection of multiple options.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/bb1e9f6f-7916-4749-9d3e-5912e0da6f1c)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/92b0bbcd-2b56-4068-a5a9-8e3afe673042)

## 🔹 Sales Quote

When you want to print Sales Quote, you will receive a data entry and configuration page. The page features several options that can be reviewed and printed.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/b565b429-8ac4-45b3-9e0f-3f5541fa33df)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/fb3801f4-3704-4fcc-9351-0de5796908c1)

1. Archive Document - To place the document in the Sales Quote Archives, it is necessary to make adjustments on the page Sales & Receivables Setup in the Archiving section.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/2a2af823-1c97-49f9-b1d2-ae6f504e0cf0)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/c36b8411-fe5f-485c-b835-a856fe4760a3)

2. Proinvoice will be printed on the document.
3. Print
4. Preview

## 🔹 Sales Credit Memo

Within the Posted Sales Credit Memo, you can review, forward, or print the document. This is facilitated through a request page that offers a selection of multiple options.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/077ba862-ec96-4d06-918a-cf0bac84be6e)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/b81ca993-4163-4ed7-aea4-23c996b3cf67)

## 🔹 Sales Invoice

Within the Posted Sales Invoices, you can review, forward, or print the document. This is facilitated through a request page that offers a selection of multiple options.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/3f2bec28-904a-46cd-b1d5-d7c2be6a2d1b)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/7858f5ca-9330-475d-b928-11e488d9cc0e)

## 🔹 Sales Shipment

On a Posted Sales Shipment, you can initiate printing with the following options based on your specific needs.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/02c34734-6029-4513-aac3-7f1bba40b19f)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/eadab24e-e3db-43bc-a797-001919c2b0d6)

## 🔹 Sales Pro Forma Invoice

Using the Sales Invoice, you have the option to print a Pro Forma invoice. After creating the Sales Invoices, you can easily generate a Pro Forma invoice directly from the document.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/16008631-8256-4189-943f-7ce7d7075dd7)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/27ef89fc-570e-4e03-ac96-c47c75874567)

## 🔹 Service Shipment

## 🔹 Service Credit Memo

Within the Posted Services Credit Memo, you can review, forward, or print the document. This is facilitated through a request page that offers a selection of multiple options.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/38659a56-719d-49ce-ac94-e053a3ba00aa)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/d3ba666a-c710-436b-b65d-231de99b15fb)

## 🔹 Service Invoice

Within the Posted Sales Invoices, you can review, forward, or print the document. This is facilitated through a request page that offers a selection of multiple options.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/40557320-4d9b-4299-8dfb-df47aebec4d8)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/df556bf8-4cc6-4e5e-824b-ee1250a3b847)

## 🔹 Warehouse Posted Receipt

Within the Posted Warehouse Receipt, you can review, forward, or print the document. This is facilitated through a request page that offers a selection of multiple options.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/ce05aa80-98f2-41df-a400-ef50775527a9)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/3f3c3966-b81f-4609-abdd-87f968f15375)

## 🔹 Warehouse Posted Shipment

Within the Posted Warehouse Shipment, you can review, forward, or print the document. This is facilitated through a request page that offers a selection of multiple options.

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/3721d9a5-5d0a-4a79-862d-4daad1104a4a)

![Items](https://github.com/NPSBeograd/NPS-Support/assets/141014255/4f44180d-e925-4b87-a2ac-73cc61ee7a76)

# 🔶 Item FA Reclassification

## 🔹 Reclass FA to Item

The following steps precede the creation and posting of this document are:
1.	Go to Reclass Item to FA list - Type in search Item to FA Reclass.
2.	Click on New to create new document
3.	Enter FA number at document header and posting dates
4.	Enter item number, location code, quantity and amount in document line
5.	All other data is transferred from setup
6.	Entered and checked data document must be posted
7.	Clicking on Post a new document is created – Posted Reclass Item to FA journal
8.	It is possible to print necessary report from the registered document

## 🔹 Reclass Item to FA

The following steps precede the creation and posting of this document are:
1.	Go to Reclass Item to FA list - Type in search Item to FA Reclass.
2.	Click on New to create new document
3.	Enter FA number at document header and posting dates
4.	Enter item number, location code, quantity and amount in document line
5.	All other data is transferred from setup
6.	Entered and checked data document must be posted
7.	Clicking on Post a new document is created – Posted Reclass Item to FA journal
8.	It is possible to print necessary report from the registered document

# 🔶 Year-end Process

## 🔹 Create No. Series Line

This functionality allows you to automatically create new No. series lines for the new business year.
In quick search type "No. series" and start Create No. Series line function. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-d2833a81-8203-4d07-9f18-1383222e6af9.png)

On the question form enter the year for which it should be created No. series, then enter the no series code we want to create on the filter tab, then clik "Ok". The system will create new no. series. You can check it on Navigate-Lines as in the pictures below

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-73b39ce5-5827-46db-adb8-4d5da170adf1.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-58b82851-4d9a-43eb-898a-13575ea4adca.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-937edd2b-c0e4-4092-bd9f-fd1d17126e84.png)

## 🔹 Closing the Income Statement

The process of closing the fiscal year begins on the NPS Closing Income Statement page. To find it, type NPS Closing Income Statement into the search bar:

![image](https://github.com/user-attachments/assets/7cfce0dd-f793-48bf-bc58-4ffadabd8a24)

Before initiating the process, ensure that accounts from class 5 and class 6 have the **Income Statement** option selected in the Income/Balance field. All other accounts in this field should be set to Balance Sheet.

On the Options tab, the Fiscal Year Ending Date is automatically populated with the fiscal year being closed and does not require manual adjustment.

Select the General **Journal Template** and **General Journal Batch** where the system will record the account lines to be closed. These will be used for automatic posting of the closure.

**The Document No.** field will specify the document number assigned during automatic posting.

The closing balance will be transferred to the **Retained Earnings Account**.

**Insert General Journal** – When this option is selected, the system will automatically populate the posting entry. If dimensions are mandatory for general ledger accounts, the entry must include all required dimensions for successful posting. To post without dimensions, this option must be turned off.

**Dimensions** – You can select dimensions if you want to post the closing of the income statement with dimensions. If you do not wish to post with dimensions, you will leave them unselected, and only one entry will be created for each account.

After closing the expense accounts, restart the process and close the revenue accounts following the same procedure. After transferring expenses to account 599 and revenues to account 699, transfer the amounts from these accounts to the accounts in class 7.

![image](https://github.com/user-attachments/assets/157704ad-624d-4ffa-be1e-fc538eafe115)

# 🔶 VAT Records – Bosnia and Herzegovina

For the functioning of the VAT ledger and its reporting, the following setup is required. Enter VAT Posting Setup in the search bar. A window will open for configuring the VAT Business Posting Group and VAT Product Posting Group, with identifiers, VAT percentages, and VAT calculation types.

![image](https://github.com/user-attachments/assets/aaf2c2c5-3d3d-4f99-91ff-4309db57a539)

In the same VAT Posting Setup table, document types are entered in the Document Type field.

**Sales Document Types:**

01 – Sales invoices for goods and services

02 – Sales invoices for personal use (non-business purposes)

03 – Sales prepayment invoices 

04 – Customs Declaration (Import)

05 – Sales Other invoices

**Purchase Document Types:**

01 – Purchase invoices for goods and services from domestic suppliers

02 – Purchase invoices for personal use (non-business purposes)

03 – Purchase prepayment invoices

04 – Customs Declaration (Import)

05 – Purchase Other invoices (invoices for services received from abroad)


![image](https://github.com/user-attachments/assets/26663271-97b8-44a1-bb26-9ea4fa88c8e7)

## 🔹 VAT Books

To comply with legal requirements, a special VAT Books functionality has been created, allowing users to configure reports for the Purchase VAT Book (KUF) and Sales VAT Book (KIF). Within the same book, it is also possible to generate other specific overviews related to VAT records.

You can access VAT Books from the menu or by entering the keyword VAT Books in the search bar.

![image](https://github.com/user-attachments/assets/d04759df-5166-4166-910c-0b989d18fc59)

The VAT books should be defined so that each section within KUF and KIF represents a separate VAT book. For both books, the following settings need to be configured:

* Column names

* VAT book groups and identifiers

A new book is created by clicking the New option. Enter the VAT book code (KUF and KIF) in the Code field and the name of the book in the Description field. For each book, appropriate columns must be defined, as shown in the example image.

![image](https://github.com/user-attachments/assets/077d9f58-c3b5-47e3-ada5-c20c3f1c6857)

KIF

![image](https://github.com/user-attachments/assets/6bbd9465-2ed7-4f9d-89e6-ca9eaa4e853c)

KUF

![image](https://github.com/user-attachments/assets/171ad330-1e96-47bf-841e-44b9ebd2e875)

## 🔹 Vat Books Groups

On the VAT Posting Groups page, you enter the VAT Identifiers that are defined in the VAT Posting Setup table. Clicking on VAT Identifiers opens a page for entering all defined identifiers. They are entered separately for KIF and KUF, with each ledger assigned its corresponding identifier.

![image](https://github.com/user-attachments/assets/48d5e8ff-d281-4e76-9e68-7061b634664c)

![image](https://github.com/user-attachments/assets/46c463e4-b15e-4cfe-8c0a-af2fa3eef214)

![image](https://github.com/user-attachments/assets/55325b45-777e-41c0-80e5-e09d51687fb0)

## 🔹 VAT Book Setup

This section displays the column names entered for the KUF and KIF books. By clicking **Edit list**, the fields can be modified.

![image](https://github.com/user-attachments/assets/33081bf0-57ca-4644-b61b-20be01239851)

## 🔹 VAT Review

You can easily modify the date filter at any time to match your needs.

![image](https://github.com/user-attachments/assets/f1f66696-f022-43fa-86fe-2d9abe1fdd95)

![image](https://github.com/user-attachments/assets/b7c0b11a-e0da-4cef-be86-0fbc2b210e4b)


## 🔹 VAT reports

The VAT reports used for Bosnia and Herzegovina are the VAT Book and VAT Return Export to CSV.

![image](https://github.com/user-attachments/assets/d44cafc0-872e-4234-b7fc-caa9b87d2461)

![image](https://github.com/user-attachments/assets/c312a92c-cde1-441c-bcaf-c92fe90f73bf)

![image](https://github.com/user-attachments/assets/719380d1-690a-41ad-ae0c-8cfb07986650)

By clicking Export VAT Books to CSV, a page for entering the date filter will open. After clicking OK, the file will be exported and ready for further import into the VAT return submission system.

![image](https://github.com/user-attachments/assets/9d51100a-1cf7-492e-9b86-c5bc7bbec7e0)

![image](https://github.com/user-attachments/assets/9282eea6-2378-4f18-ac36-91dd77b06d2f)

# 🔶 Fiscalization for Bosnia and Herzegovina

To establish a connection between the fiscalization service and Business Central, you need to search for Service Connections -> Fiscalization Application Setup (BIH).

![image](https://github.com/user-attachments/assets/f22d1a3b-fb36-4e11-9994-7e8ec33e19e5)

A setup page will appear where you need to select Fiscalization Implementation (TRING) and configure the URL, as shown in the image.

![image](https://github.com/user-attachments/assets/3c6bb583-38e6-4ec6-b8ae-efd194e58d46)

You will get the URLs in the Service tab and the Service Paths tab.

![image](https://github.com/user-attachments/assets/8665071d-cdd9-4d3e-ae62-c9f65bd0306c)

The final step is to click **Enable**, and the connection will be activated. The remaining options within the setup are explained further in the text.

![image](https://github.com/user-attachments/assets/d6e586de-29ea-4d57-a031-4a7af3993872)

## 🔹 Printing of the fiscal receipt

From the Posted Sales Invoices document, initiate the Print Fiscal Receipt with Customer action.

![image](https://github.com/user-attachments/assets/93260f8e-5a9d-45fe-b68d-26a9d30b61a6)

**Note:** If the invoice is in a foreign currency, it will be sent to fiscalization in the local currency.

Once the invoice is successfully fiscalized, it will receive a **Fiscal Inv. Sales No**., which can be seen in the **Invoice Details tab**.

![image](https://github.com/user-attachments/assets/d5b8d967-35ed-4bb2-8cfc-17caebb565e8)

## 🔹 Print a duplicate fiscal receipt

On the fiscal receipt printout, you have the option to select **Print Duplicate Fiscal Receipt**. This function is initiated from an evidenced sales document. The functionality allows the fiscal receipt to be reprinted from the fiscal printer.

![image](https://github.com/user-attachments/assets/13de3a3e-d9fb-4211-8028-9b35c02a0baa)

## 🔹 Sales Credit memo

When the credit memo is created through the **Cancel** function, a correction credit memo is generated. During document copying, the fiscal receipt number from the invoice being claimed will automatically populate the **Fiscal Inv. Sales No.** field on the posted sales credit memo. Each sales credit memo will display the fiscal receipt number being reversed in the **Credit Memo Details** tab.

![image](https://github.com/user-attachments/assets/5b37608a-cc76-46ab-965d-28f552b351fe)

![image](https://github.com/user-attachments/assets/657d113b-7825-4ada-b487-d03b1a8e5554)

If the fiscal receipt number needs to be added or modified, it can be done by updating the document.

![image](https://github.com/user-attachments/assets/6a6fa70e-2cd0-4219-abc3-fdae78e44aa1)

## 🔹 Report Printing

Reports are printed from the settings menu. First, navigate to **Service Connections**, and then select Fisc. Application Setup (BIH).

![image](https://github.com/user-attachments/assets/40931bdf-2308-4384-a127-12f1deba5779)

![image](https://github.com/user-attachments/assets/157ed475-cc8b-4134-9cb7-c23b3baf243f)









































































