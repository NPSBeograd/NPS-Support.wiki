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

<img width="846" height="555" alt="image" src="https://github.com/user-attachments/assets/9fd3d852-bc13-455a-81c4-f542a5ce2679" />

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


<img width="923" height="364" alt="image" src="https://github.com/user-attachments/assets/2649de76-3093-4994-b7f5-7c26f6aaca4c" />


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







