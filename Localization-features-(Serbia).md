# 🔶  Contact Customer Vendor same No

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

In the posting section on Cash Desk Details, fill in:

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



## 🔹 Closed and Post Cash Report

After entering all transactions, it is necessary to change the status of the Cash Report to "closed".
When the Receipt/Withdrawal order is posted, the Chas Report can be closed.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e8d891d3-1461-4e1f-ab42-de4f8281a43a.png)

If some corrections are needed, the Chas Report can be reopen via the Reopen function. 

The Cash Report can be printed by clicking on the print function.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b7a2a681-4bcd-4b22-a81a-5a40d322a17f.png)

## 🔹 Correction Select Lines and Reverse

It is necessary to create a new Cash Order, where the correction is made. Select lines gives us lines that you can choose. You choose what needs to be corrected.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-f0e3689c-21b1-4342-b210-e0ecaa7c54b0.png)

If you want to Revers the entire cash order, you do it on posted cash orders. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-841828b4-d42f-415e-937c-97a6dc10ef16.png)

# 🔶 Debit Credit Amounts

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









