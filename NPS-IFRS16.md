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


## 🔹 IFRS16 Setup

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




