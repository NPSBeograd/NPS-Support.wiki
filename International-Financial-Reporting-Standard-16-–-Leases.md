# 🔶 Overview

IFRS 16 is an international accounting standard that regulates the accounting treatment of leases and has been applicable since January 1, 2019. Its application requires that leases be recognized through a right-of-use asset and a lease liability, which means that the lease is treated similarly to the purchase of an asset financed through borrowing.

The NPS enhancement for IFRS 16 simplifies the creation and tracking of contracts, schedules, and fixed assets in accordance with the standard.
This guide introduces the functionalities provided by the enhancement, including:

•	Creating a contract as the main carrier of the schedule by monthly installments, with a clear distinction between principal and interest,

•	Calculating the present value of the schedule for the fixed asset,

•	Creating a fixed asset directly from the contract, with a clear indication that the asset is linked to a specific IFRS 16 contract,

•	Automatic posting and reversal of monthly schedules,

•	Changing the interest rate after a certain period and generating a new version of the schedule for the same contract,

•	Summary and periodic statistics displaying paid liabilities (long-term and short-term), interest, and lease expenses based on the schedule.


# 🔶 IFRS16 Setup

The first step in the setup process is to create No. Series on the Number Series page.
It is necessary to define separate number series for IFRS 16 contracts and for IFRS 16 fixed assets (i.e., fixed assets that will be linked to IFRS 16 contracts).

<img width="1019" height="306" alt="image" src="https://github.com/user-attachments/assets/52581ddc-6336-49c4-bf67-42bf67b23f51" />

After that, it is necessary to create a depreciation book for the fixed assets covered by the IFRS 16 standard.

<img width="982" height="344" alt="image" src="https://github.com/user-attachments/assets/89a452bc-6b35-4537-a245-5369b29d2011" />

After creating the number series, continue with the setup by searching for IFRS16 Setup.

<img width="946" height="263" alt="image" src="https://github.com/user-attachments/assets/81d2221b-3eb8-452e-97d6-4704618b5a09" />


The setup page will open.

1.	On the General tab, enter the number series for contracts.


<img width="910" height="523" alt="image" src="https://github.com/user-attachments/assets/3178261f-556e-4919-9ab8-49c63c1be8ca" />


2.	On the Fixed Asset tab, enter the number series for the fixed asset, the depreciation book, and the posting groups for fixed assets. All entered data will be automatically transferred to the card of the fixed asset created for IFRS 16.

3.	On the Short-Term Liabilities tab, fill in the fields related to the schedule lines. Based on this data, the schedule will always clearly separate short-term and long-term liabilities, with a 12-month period defined for short-term liabilities.


## 🔹	FA Posting Groups

On the Fixed Asset Posting Group page, it is necessary to define the following fields:
-	Acquisition Cost Account

-	Accum. Depreciation Account

-	Depreciation Expense Acc.

-	IFRS16 Long Term Liabilities

-	IFRS16 Short Term Liabilities

-	IFRS16 Interim Credit Account

-	IFRS16 Interest Expense


<img width="1019" height="239" alt="image" src="https://github.com/user-attachments/assets/4835358c-ddfe-488e-a7fd-3245f810c28d" />


## 🔹	Versions and Status of the Schedule

A single contract can have multiple schedules. The schedule number consists of the contract number plus the schedule number (sequentially 01, 02, 03).
The image shows a single contract with two schedules and multiple versions.

<img width="918" height="619" alt="image" src="https://github.com/user-attachments/assets/a0e2b938-ddae-48c8-a3a9-f44f7da711ce" />

The version number of a schedule is automatically increased each time a new version of the schedule is created (e.g., if the leasing provider issues a new schedule for the same contract due to a change in price or contract terms).  
For the same contract, there can be multiple schedules, and each schedule can have multiple versions (Version 1, 2, 3, 4, 5, etc., depending on the number of changes to the schedule for the same contract).

The version number also tracks the status of the version. Each version can have its own status.

The status of a schedule version can be:

•	New – the initial status, before the schedule is confirmed.

•	Active – after the schedule is confirmed, it receives the status Active. At this point, the contract itself also automatically changes to Active.

•	Old – assigned to an existing version when a new version of the schedule is automatically created due to a change in price (the old schedule 
becomes Old, and the new version is New until it is confirmed and becomes Active).

•	Closed – automatically assigned when the last installment in the schedule is posted/paid.

The contract status and the schedule version status are interconnected and automated:

•	A schedule in New status changes to Active, and the associated contract automatically changes from Pre-contract to Active.

•	When the last installment is posted, the schedule changes from Active to Closed, and the contract automatically changes from Active to Closed.

Deleting an active schedule is not allowed. You can only delete a schedule that is in the New status.

<img width="702" height="234" alt="image" src="https://github.com/user-attachments/assets/fec4e04f-8370-4349-b4cf-ad1a0f146c6e" />

Deleting a contract is not possible when the contract is active. Deletion is only allowed when the contract is in Pre-contract status.

<img width="1019" height="621" alt="image" src="https://github.com/user-attachments/assets/d31c4b9f-c607-454e-ae11-95db867bdc90" />


# 🔶	IFRS16 Contract

Enter IFRS16 Contracts in the search.

<img width="842" height="229" alt="image" src="https://github.com/user-attachments/assets/9a105ff9-9f43-439b-8ef5-10718af1eaa4" />

The IFRS 16 Contracts list will open. On this page, click the New action to create a new contract.

<img width="1019" height="330" alt="image" src="https://github.com/user-attachments/assets/34c09dfb-53fa-456e-8715-108a37476a3d" />

On the General tab of the contract, the following fields are filled in:

1.	Contract Number – transferred from the number series.

2.	Contract Status – can be Pre-contract, Active, or Closed.

•	Pre-contract – the status of the contract before the schedule on the contract lines is confirmed.

•	Active – the status after schedule is confirmed and all due installments are posted.

•	Closed – automatically assigned when the last installment is posted.

3.	Contract Date – enter the date the contract was signed with the leasing provider.

4.	Contract Description – enter a short description of the contract.

5.	External Contract No. – enter the contract number provided by the leasing provider.

6.	Vendor No.– enter the code of the vendor with whom the contract was concluded.

7.	Vendor Name – this field is not editable; it is automatically populated based on the entered vendor code.

8.	Currency Code – a mandatory field, marked with an asterisk. After entering the currency, the contract lines become available, which consist of the schedules.

9.	Contract Notes – a free text field for entering additional information if needed.

After entering the currency, the IFRS16 Schedule tab will become available. Then, click the New action, as shown in the image below.

<img width="967" height="496" alt="image" src="https://github.com/user-attachments/assets/c26b3011-850c-484b-ba50-59087c771533" />

By clicking New, the message will appear Do you want to create a new schedule for the selected contract?

Clicking Yes opens the schedule for the given contract. 

<img width="559" height="195" alt="image" src="https://github.com/user-attachments/assets/8f0fd97e-6b76-4ab2-ac98-9b9557722ecc" />

<img width="912" height="542" alt="image" src="https://github.com/user-attachments/assets/38c399c5-68cb-4667-aac2-d54a24c0635b" />

The Schedule page opens, where certain fields cannot be edited. These fields are Contract Number, Contract Date, Schedule Number, Version Number, Version Status, Vendor Number, Vendor Name, and Currency Code. Mandatory fields are marked with an asterisk.


## 🔹	General tab of the schedule

Fields marked with an asterisk are mandatory. These are: Installment Amount including VAT, Fixed Interest Rate, Lease Starting Period and Number of Payments. By entering the number of installments, the system will automatically calculate and fill in the contract end date.

<img width="1019" height="531" alt="image" src="https://github.com/user-attachments/assets/615cbe15-f927-4b14-8027-5df4d441badf" />

The Lease Starting Date of the schedule can be in the middle or at the end of the month. In this case, even if the contract has, for example, 36 installments, the schedule will have 37 periods, because the first and last installments are calculated proportionally and together makeup one full installment.

<img width="1019" height="346" alt="image" src="https://github.com/user-attachments/assets/4a981afe-44e1-4119-8e25-0c714a7e1e21" />


## 🔹	Schedule Line

After filling in the required fields (Installment Amount including VAT, Fixed Interest Rate, Lease Starting Period, and Number of Payments), the system will automatically create the schedule lines. The General tab of the plan displays the Present Value (PV).

<img width="1019" height="503" alt="image" src="https://github.com/user-attachments/assets/227ba75c-07f2-449f-99bb-4967f9b030ec" />

In the schedule lines, the following will be displayed: line number, period start date and period end date, principal amount, interest amount, monthly payment, as well as the closing balance. On line 1 of the Schedule, in addition to the calculated values, the present value is also displayed, which is the value of the fixed asset.

<img width="1019" height="238" alt="image" src="https://github.com/user-attachments/assets/b0586cea-f909-45a7-abb4-4e5ad08106aa" />


## 🔹	Exclude Interest First Payment

Exclude Interest from the First Payment is an option located on the General tab within the Schedule. When this option is enabled, the interest will not be calculated or displayed in the first installment during the schedule calculation. This is useful in situations where the schedule requires the first installment to include only the principal amount without any interest.

<img width="899" height="320" alt="image" src="https://github.com/user-attachments/assets/01fd0dda-9502-47aa-a057-2b606dbf27c5" />


<img width="911" height="378" alt="image" src="https://github.com/user-attachments/assets/416d9d94-3b21-4e79-aff8-c5c93273ad1e" />


## 🔹	Creating a Fixed Asset from the Schedule

After entering all the required data, it is necessary to create the fixed asset, which is generated directly from the General tab of the Schedule. This is done by clicking the three dots next to the Fixed Asset No. field.

<img width="836" height="337" alt="image" src="https://github.com/user-attachments/assets/a56e20f0-edc4-4c4e-896d-b7441b23ea7b" />

<img width="612" height="205" alt="image" src="https://github.com/user-attachments/assets/2da943a4-456b-4fdc-a4ae-de6ea8b586ca" />

The fixed asset will be created according to the number series defined on the IFRS16 Setup page, along with the Depreciation Book Code and the FA Posting Group, which are also configured on the same page.  The acquisition cost will not be displayed on the fixed asset until the Schedule is confirmed.

<img width="1019" height="509" alt="image" src="https://github.com/user-attachments/assets/649fec2b-e7dc-41b0-a3cf-16e9eee94843" />


## 🔹	Confirming Schedule

Once you have verified that the schedule amount matches the plan provided by the leasing vendor, you can confirm the schedule by using the Confirm function.

<img width="948" height="335" alt="image" src="https://github.com/user-attachments/assets/e2966c0f-13ff-422e-b239-62c9277b62b7" />

<img width="661" height="219" alt="image" src="https://github.com/user-attachments/assets/730c529c-671e-46c4-a98e-0e7ecbcbd0e4" />

After confirming the schedule:

1.	The contract status changes from Pre-contract to Active.

2.	The schedule version status changes from New to Active.

Contract image – Contract status ACTIVE.

<img width="936" height="651" alt="image" src="https://github.com/user-attachments/assets/21528d9b-a131-4eed-9e94-ca5c131ed4ad" />

Schedule image – Version status ACTIVE.

<img width="804" height="417" alt="image" src="https://github.com/user-attachments/assets/6271e8bd-31a9-4024-b9f8-dddc5d99d002" />

After confirming the schedule:

1.	All fields on the schedule will be locked (they cannot be changed).

2.	The General tab of the schedule displays the short-term and long-term liabilities.

Schedule image – General tab after confirming the contract (short-term and long-term liabilities).

<img width="1019" height="294" alt="image" src="https://github.com/user-attachments/assets/bb0c4a59-f213-4896-a0f6-02561e378fed" />

3.	The acquisition cost of the fixed asset will be automatically recorded on the fixed asset.

Fixed asset card image – after confirming the contract.

<img width="981" height="326" alt="image" src="https://github.com/user-attachments/assets/2c783c0c-34eb-4bb1-acea-661908c960f8" />

4.	The Liability Term Type field on the schedule lines will be filled in with the values Short-term and Long-term.

Schedule lines image – short-term and long-term liabilities.

<img width="984" height="257" alt="image" src="https://github.com/user-attachments/assets/eae068fd-647e-47ba-861c-aaef71d36370" />


5.	The Accruals Posted checkbox will be marked on the schedule lines.

Schedule lines image – Accruals Posted.

<img width="945" height="180" alt="image" src="https://github.com/user-attachments/assets/feeea15b-c593-4cdd-b19d-cbf8cbc185fc" />

General Ledger entries after confirming the schedule - After confirming the schedule, the system automatically posts the acquisition cost of the fixed asset, as well as the short-term and long-term liabilities according to the contract date. For each period, a separate posting line is created with a unique General Ledger Entry No.. Vendor entry numbers are important, as they are used later when posting due installments and closing liabilities.

<img width="977" height="617" alt="image" src="https://github.com/user-attachments/assets/01a02783-75e0-4ae0-ab2e-98de8bdcc666" />


# 🔶  Accruals Posted - schedule

To post a monthly installment of the schedule, use the Accruals Posted action on the schedule lines. Select the line you want to post and then run the action.

<img width="1019" height="233" alt="image" src="https://github.com/user-attachments/assets/755d6456-9b3f-4c84-aff5-cee2fd6ae07d" />

After posting the selected line on the schedule, the Accruals Posted field for that installment will be automatically marked. Additionally, the system will automatically transfer the first long-term installment to short-term liability, so that at any time the schedule shows 12 short-term installments in accordance with accounting rules.

*For example, if you have posted the first installment on the schedule, the system will automatically reclassify the 13th installment (which was previously long-term) as short-term.

Schedule image (from Business Central Excel) after posting the first installment, showing the transfer of an installment from long-term to short-term liability and displaying 12 short-term installments.

<img width="1019" height="339" alt="image" src="https://github.com/user-attachments/assets/22f56a55-88b5-4321-a12e-76573d958fe2" />

The system does not allow skipping the posting of installments on schedule. Installations must be posted in the order they are defined; otherwise, an error will be displayed.

Error message image.

<img width="670" height="281" alt="image" src="https://github.com/user-attachments/assets/d76813f9-18be-4469-a52a-8ac19513c4c0" />


In the General Ledger entries, we can see:

1.	That one installment has been posted, including the principal amount, lease cost, and interest cost.

2.	That the liability has been transferred from a long-term installment to a short-term installment.

3.	That exchange rate differences are included in the posting of the installment.

<img width="980" height="286" alt="image" src="https://github.com/user-attachments/assets/4364798c-306f-4ca1-b445-7f43cacccf19" />

# 🔶 Reverse Posted Accruals

Business Central does not allow reversing an arbitrary installment. If the last posted installment was number 7, the reversal must start from it. It is not possible, for example, to reverse installment number 4, because installments 5, 6, and 7 have already been posted. If you attempt to reverse an installment out of order, the system will display an error.

<img width="609" height="258" alt="image" src="https://github.com/user-attachments/assets/99f1d20d-14da-436c-90e6-2c37912eee14" />

Reversing an installment is initiated using the Reverse Posted Accruals action. You need to select the line you want to reverse and then run the action. A prompt will appear: Do you want to reverse Posted Accruals for contract UGIFRS0-044, schedule UGIFRS0-044-03, period 7?

<img width="974" height="244" alt="image" src="https://github.com/user-attachments/assets/a4865401-6626-4981-b3a7-039eb9376852" />

<img width="628" height="212" alt="image" src="https://github.com/user-attachments/assets/8c23ee52-e538-40c2-b135-54ad1b7811dc" />

On the schedule, for the line that has been reversed, the Accruals Posted checkbox will be unmarked.

<img width="995" height="214" alt="image" src="https://github.com/user-attachments/assets/de872edb-7a43-4042-a9be-dffbf44e3aae" />

In the General Ledger entries, Business Central automatically performs two actions:

1.	It reverses the related entries (because they were previously closed) and reverses the exchange rate differences that occurred when posting the installment from the schedule.

2.	It creates a reversal journal and automatically posts it.


We can see that the installation has been reversed (principal, interest, and lease cost), as well as the reclassification from long-term to short-term liability. In this way, the last short-term installment is automatically returned to long-term on the schedule and in the Vendor Ledger Entries.
General Ledger entries image – posting reversal of the monthly installment:

1.	Reversal of the installment and the long-term to short-term reclassification

2.	Reversal of exchange rate differences

<img width="1019" height="358" alt="image" src="https://github.com/user-attachments/assets/45c1f54b-b2ff-4f28-bebd-b0bae69ddfa5" />

<img width="1019" height="358" alt="image" src="https://github.com/user-attachments/assets/4b8334fe-c67e-4055-bd66-71b9a3077448" />

The journal created by the reversal has the letter “S” prefixed to the contract number, as shown in the Document No. field. This makes it clear that the journal was generated because of reversing an installment.

# 🔶 Create New Schedule Version 

If the contract terms have changed, requiring a modification (e.g., a change in price or interest rate), this is done using the Create New Schedule Version action on the existing contract.

<img width="930" height="598" alt="image" src="https://github.com/user-attachments/assets/4b1e80c9-3f81-4081-8102-4355face53b0" />

You will be prompted: Do you want to deactivate schedule UGIFRS0… version 1 and create a new schedule with version 2?

<img width="678" height="230" alt="image" src="https://github.com/user-attachments/assets/3615fd7a-fa5d-4ffc-8f20-f64759ac509a" />

The action allows you to:

1.	Create a new schedule.

2.	Enter the new modifications (price and interest rate) on the new schedule.

3.	The contract itself will display two versions of the schedule (version 1, 2, 3, 4… depending on how many changes have been made to a single schedule).

4.	Each schedule has its own status.

A schedule that was previously in Active status is now in Old status. The Old status indicates that the contract terms have been changed, and no modifications can be made to that schedule. If you attempt to reverse or post any installment from a schedule in Old status, the system will display an error.

<img width="566" height="261" alt="image" src="https://github.com/user-attachments/assets/2dd5f285-114e-41fb-83ec-9884845669c3" />

The newly created schedule is initially in New status. Enter the updated contract terms on this schedule, and once it is confirmed, its status will change to Active.

<img width="1019" height="204" alt="image" src="https://github.com/user-attachments/assets/edf9c86b-1f3d-4d6a-9669-aecf07240d8c" />

On a new payment schedule, the fixed assets, number of payments, and the start and end periods are locked and cannot be changed. Only a new price and new interest rate can be entered, as these are editable fields. After entry, the system will validate the rows of the schedule.

After making changes, it is necessary to confirm the schedule using the Confirm action so that the Liability Term Type (long-term and short-term) is assigned to the schedule rows and the price change posting is triggered.

New schedule header image.

<img width="999" height="456" alt="image" src="https://github.com/user-attachments/assets/053bcada-1fbb-4480-90dc-018dcf0466c5" />

<img width="1019" height="446" alt="image" src="https://github.com/user-attachments/assets/cda28c3d-037e-40b8-8000-1961c1734774" />

<img width="558" height="190" alt="image" src="https://github.com/user-attachments/assets/bffb66a8-57e9-43bd-ac86-49d06203c263" />

<img width="562" height="192" alt="image" src="https://github.com/user-attachments/assets/65fa1727-1ba7-4578-9944-58956190b51f" />

By using the Confirm action, the entries are posted, and the system will:

1.	Reverse the entries from the old repayment plan.

2.	Post new entries according to the new repayment plan.

3.	The difference between the old and new repayment plan represents the amount of the fixed asset, which will be additionally posted to the existing fixed asset.

4.	Document number – The prefix DE (DE-UGIFRS0-052-01-2) before the contract number indicates that a deactivation has been posted and the price on the repayment plan has been changed.


After confirmation, in addition to the generated entries and the maturity of liabilities, the status of the repayment plan is changed to Active. 
We can see that version 1 is in Old status, while version 2 is in Active status.

<img width="1019" height="235" alt="image" src="https://github.com/user-attachments/assets/70b6bba8-d09e-4656-b55a-7713f912eb43" />

After confirming, it is possible to proceed with posting individual installments, as well as posting subsequent changes to the contract terms, if needed.

# 🔶	Schedule Statistics


Statistics can also be accessed from both the Contract page and the Schedule page by running the Statistics action.

Image: IFRS16 Contract

<img width="1019" height="617" alt="image" src="https://github.com/user-attachments/assets/975b17ff-faa3-4f55-9ced-cd0d5325ac1b" />


<img width="1019" height="456" alt="image" src="https://github.com/user-attachments/assets/c616129d-90c9-43a0-b7b6-707917445f12" />

The Statistics page provides an overview of all posted general ledger entries and additionally displays summary information, such as open entries and the amounts of long-term and short-term liabilities that have already been posted.

<img width="992" height="558" alt="image" src="https://github.com/user-attachments/assets/d1fb0681-c684-44eb-9221-0a9bfd0c86a9" />


On the General tab, you can find the basic information, such as the Contract number, Schedule number, Version number, and Present Value (PV).

On the Repayment Schedule History Review tab, there are linked fields that allow you to view all posted entries. Clicking on a linked field opens the related general ledger entries and vendor ledger entries.

<img width="1009" height="216" alt="image" src="https://github.com/user-attachments/assets/de6bdb61-338b-41ce-b982-3d08ee1d51e0" />

The General Ledger Entries on the Schedule show all entries that have been posted according to the Schedule.


# 🔶	Depreciation of Fixed Asset

Depreciation is performed in the standard way by running the Calculate Depreciation action. For a fixed asset related to IFRS 16, you can trigger this action directly from the fixed asset card, which can be accessed either from the payment schedule or via the search by entering Calculate Depreciation.


<img width="858" height="243" alt="image" src="https://github.com/user-attachments/assets/5c16d9d4-0b5c-4642-9632-2e263f2b7d70" />


<img width="1019" height="707" alt="image" src="https://github.com/user-attachments/assets/6947a15f-a50f-4913-a23f-604ac4ffda79" />


<img width="707" height="233" alt="image" src="https://github.com/user-attachments/assets/7660cb45-d70e-4d8d-944a-9b6a3426f6d8" />





