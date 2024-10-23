# 🔶 Overview

The NPS Payment Discounts functionality enables the creation of discounts based on early payments from customers within defined time periods, encouraging timely payments. Customers who make payments before the due date can receive a discount percentage defined by the user according to their needs.

Each invoice that includes items eligible for an early payment discount, reduced by the discount amount, can be settled through a sales credit memo. Our functionality allows the generation of these credit memos in a single step, whether for one or multiple customers, with automatic recording on the sales credit memo list.

The sales credit memo list clearly indicates which credit memo was created for the payment discounts, providing the user with a real-time overview of which customers have been issued a sales credit memo. Additionally, a report is generated to display the realized payment discounts amounts at the invoice level and summarized per customer.

This functionality is of great importance for users who apply this business policy to their customers.

# 🔶 Settings

The first step is to create a matrix that can later be defined for the customer or on the sales document. The creation of discount matrices is done through Customer Discount Groups.

![image](https://github.com/user-attachments/assets/6154478f-6f06-410d-976e-22c03f30c51b)

It is possible to modify existing created matrices or to create a new one. To edit, click on **Edit List (1)** and enter the desired changes. To create a new matrix, select **New (2)**, which opens a new window where you need to define a unique matrix code.

![image](https://github.com/user-attachments/assets/2b26c220-1229-447a-b89c-a4b175f61fce)

Once the matrix is created, it is necessary to define discounts by items for a specific period. Select the option Navigation -> Edit Payment Discounts.

![image](https://github.com/user-attachments/assets/03d75e14-065e-41f7-9d82-f7e3a8695333)

For each item for which a discount is approved, it is necessary to enter the discount percentage in the appropriate column.

![image](https://github.com/user-attachments/assets/4ed6bd00-b027-472d-aecd-057cc7f0bfe3)

## 🔹 Export to Excel and Import from Excel Matrix

The Sales Payment Discount page, there are options to Export to Excel and Import from Excel. Users can quickly define discounts by period and then re-import the same exported Excel file after making changes and entering data.

![image](https://github.com/user-attachments/assets/b62c5a6a-b304-4454-8121-ab9339f97448)

## 🔹 Payment Terms

Payment terms are configured at the Payment Terms page, which is accessed through the search. A list of all defined payment terms opens. It is possible to edit existing terms by clicking on Edit List (1) or Home -> Edit (2). A new payment term is created by selecting the New (3) option.

![image](https://github.com/user-attachments/assets/5933187d-0dd8-4e03-a2d7-8ff99441154f)

By selecting New, a new row is created in the list, where you need to enter the Code, Calculation Date, Due Date (in the format 10D – ten days, etc.), and a Description. Payment terms are important as they are entered into the customer card.

![image](https://github.com/user-attachments/assets/8f8d9831-2ec1-4c5e-ba65-3f23ee610764)

## 🔹 Customer Setup

On the customer card for which discounts apply, it is necessary to select the Customer Discount Group, which represents the discount matrix for that customer.If a new matrix needs to be created, select the New option.

![image](https://github.com/user-attachments/assets/3f36c26f-91c0-4dc6-bc8f-d5cd59aeaf3a)

On the customer card, you also need to select the Payment Terms Code. In the Payments tab, choose one of the existing payment terms. If the desired payment term is not available, a new one can be created by selecting the New option.This field must be filled out as it is essential for calculating discounts.

![image](https://github.com/user-attachments/assets/1d5d5e5e-9934-422f-ae19-b476dcd1cb18)

# 🔶 Creating Sales Order

New document is created where it is essential to first select the customer for whom the order is being placed. By selecting a customer, all relevant fields previously filled in on the customer card (such as code, name, address, posting group, payment terms, etc.) are automatically populated. In the Due Dates tab, the dates for each defined payment discount are displayed. The condition for these dates to be printed is that the Payment Terms Code must be filled in.

![image](https://github.com/user-attachments/assets/f5fe2d29-76f9-4a62-9bed-db0e62e0c171)

The next step is to enter the rows, i.e., the items for sale. In the sales order rows, select the type of Item (1) and choose the desired item in the quantity field. By clicking on the three dots (2) in the Quantity field, a new window opens where the item can be selected. 

![image](https://github.com/user-attachments/assets/3a633926-4ebc-44b4-adc8-f81aca217795)

Next, it is necessary to enter the quantity for that item in the sales order row. For each row, i.e., item entered in the sales order, the discount percentage can be seen based on the relevant payment discount.

![image](https://github.com/user-attachments/assets/f5556176-ab01-4386-a1f9-8e4f86c02d30)

After all rows have been entered and the document is ready, the delivery and invoicing of goods result in a posted sales invoice, and the created sales order disappears from the list. Posted invoices can be found through the search. Additionally, an entry is created in the customer ledger with the total invoice amount without discounts, as well as amounts depending on the applied payment discount and payment date.

# 🔶 Sales Credit Mamo

After the customer makes a payment and it is linked to the corresponding invoice, approvals are created to close the invoices for the amount of the discount received. The invoice is closed for the payment amount, but there remains a difference between the payment and the original invoice amount. Enter Create Pmt. Discount Cr. Memos in the search.

![image](https://github.com/user-attachments/assets/02cb7aef-77dd-426a-816b-d684c5ba44b7)

This process can be initiated for a specific customer, multiple customers, or a certain period by selecting the appropriate filters.

![image](https://github.com/user-attachments/assets/04e81945-0cbf-4db1-b51b-4eb74f2da058)

The created credit memo is on the Sales Credit Memos page.

![image](https://github.com/user-attachments/assets/25bf6f00-0ea0-4ed0-8bfc-780df8a352cc)

The credit memo lines contain information about the related invoice and the corresponding amount. This action creates one credit memo per customer, which is why a single credit memo can include multiple invoices.

![image](https://github.com/user-attachments/assets/4d397a67-24c1-4caf-9555-3da53f3b71b2)

## 🔹 Manually Created Payment Discount Credit Memo

In cases where a payment discount credit memo is manually created for a posted sales invoice, it is necessary to mark that posted sales invoice as having received a payment discount, so the system does not include it in the automatic creation of payment discount credit memos. On the posted sales invoices, the Apply Discount action needs to be triggered.

![image](https://github.com/user-attachments/assets/90ea16ea-74dd-4785-a2cc-daa2dc060d04)

![image](https://github.com/user-attachments/assets/8f8ad2a3-511d-4fe7-863a-563582de21cf)

This action checks the Subsequent Discount field on the posted sales invoice, indicating that a payment discount credit memo has been manually created for that invoice. As a result, the system will not consider it during the automatic creation of payment discount credit memos.

![image](https://github.com/user-attachments/assets/fbd037c8-2cf4-48bf-a7fe-805607b22164)

![image](https://github.com/user-attachments/assets/dc690b6b-28f7-4281-a76d-f73a90867409)

# 🔶 Payment Discounts Summary

The report can be generated for all customers or filtered by a specific customer. In the search, type Payment Discounts Summary.

![image](https://github.com/user-attachments/assets/40c2dada-d0cd-48c2-b081-010ceebe7346)

![image](https://github.com/user-attachments/assets/f58d5ba2-1cc4-424c-a320-79255ae85c44)

The report provides information on planned and realized payment discounts for each customer. Data is available at the invoice level and as a summary for the customer.

![image](https://github.com/user-attachments/assets/653caf60-0ea4-464e-97de-4af504bb3705)










