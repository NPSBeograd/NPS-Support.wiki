# 🔶 Overview
NPS Sales Price Inventory Value allows you to create and post retail calculations for legal entities primarily engaged in retail. When items are transferred from the wholesale to the retail warehouse, Business Central will automatically generate and post the retail calculation. Additionally, inventory can be directly procured at the retail location, with the retail calculation being generated during the posting of the procurement. This process can be tracked through value entries and general ledger entries.
Retail prices are defined in sales price lists, where you have the option to make adjustments when prices change. We recommend creating a new price list for every retail price change to maintain a history of changes and to keep an overview of previous prices. The calculation will be generated for each sale if the sales invoice includes an item from the retail location whose price is defined in the active price list.

# 🔶 Settings

To obtain postings to the general ledger for retail calculations, you need to set up the Margins Account and Calc. VAT Account on the Inventory Posting Setup page.

![image](https://github.com/user-attachments/assets/e6e09de6-39ef-41a8-b2d6-11d105854f14)

Enter Location in the search to get a list of created locations. Clicking on this will create a new location.

![image](https://github.com/user-attachments/assets/f9f78dac-7449-42eb-ac65-dc54c0b444d4)

At the location, it is necessary to assign a No. Series for adjustments and mark it as a retail location. For each retail location, you need to indicate the following in the Retail section:

1.	**Retail Location** - Specifies wheather Location is used for Retail.
2.	**Posted Sales Price Invt. Adj. Nos.** - Specifies the Nos. Code linked to Sales Price Inventory Adjustment Report that are posted from a Price List.

![image](https://github.com/user-attachments/assets/6becfa6b-5387-443a-a10e-591436c5971f)
![image](https://github.com/user-attachments/assets/582e5b42-cf27-47b1-9bc6-a2838c5a1f4f)

# 🔶 Sales Price List

The Sales Price List page shows all price lists that are in Active and Inactive status. Inactive price lists contain prices that were valid before the activation of a new price list for the given retail location. Each retail location can have only one active price list. Business Central always uses prices from the active price list, while prices from inactive price lists are not taken into account.
Price List No. are set up on the Sales and Receivables Setup page.

Price List No. are set up on the Sales and Receivables Setup page.

![image](https://github.com/user-attachments/assets/a3813a6c-7d7f-4c5d-b982-f9ab4d3f02d4)

![image](https://github.com/user-attachments/assets/6e0040b6-798d-4705-a768-64c16cded3c5)

![image](https://github.com/user-attachments/assets/b30d7ee8-c36e-4441-b91a-32a2eff88262)

![image](https://github.com/user-attachments/assets/0522d267-cc6a-4ffd-825a-660aaa368765)

When you click New on the Sales Price Lists page, a price list opens where you fill in the following fields:

**Code **– Assigned from the configured number series.

**Description**– Specifies the description of the price list.

**Assign-to Type** - always use the Customer Price Group. Which is also added to the customer card, as shown in the picture.

**Assign-to No** - It determines the code of the customer price group.

![image](https://github.com/user-attachments/assets/5d7ac7b0-f296-4fe2-9746-76395aea310f)

![image](https://github.com/user-attachments/assets/64e53d12-287f-4878-85e4-83f0ddc3ff8b)

**VAT Bus. Posting Gr. (Price)** - Specifies the default VAT business posting group code

**Price Includes VAT** - Specifies the if prices include VAT.

**View Columns for **- It uses price, price, and discount. That's the type of price list.

**Status **- Indicates the current state of the price list. It can be in one of the following phases: draft, allowing editing; inactive, where editing or usage is not possible; or active, where editing can be enabled, and the price list is used for price calculations.

**Currency Code** - Determines the currency code of the price list.

**Starting Date** - Specifies the date from which the price list is valid. 

**Ending Date** - Specifies the last date until which the price list is valid.

**Allow Invoice Discount** - Determines whether the invoice discount is allowed. You can change this value in the lines.

**Allow Line Discount** - Determines whether line discounts are allowed. You can change this value in the lines.

**Retail Location** - Specifies the retail location for which the price list is used. A retail location cannot have more than one active price list.

![image](https://github.com/user-attachments/assets/64fe2b6c-6922-4aee-b9ab-ca0158ca7670)

_Note: We recommend that each customer price group be associated with a single location. Although a customer price group from one location can be used for other locations, Business Central recognizes the price in the price list based on the location and the customer price group. It is important to know that a customer price group assigned to another location does not contain the same items. Otherwise, Business Central will report an error if this rule is violated._

## 🔹 Price Change - Copy Lines

For every price change, you need to create a new price list. Creating a new price list allows you to preserve the history of all previous prices and price lists. Each price list has its own active period. When you want to activate a new price list, in addition to filling out the General tab, you can use the Copy Lines action to fill in the lines. While creating a new price list, its status is always set to Draft.

_Note: The validity dates of price lists at the same location must not overlap. The end date of the previous price list is 31.05.2024, and the start date of the new price list is 01.06.2024_

![image](https://github.com/user-attachments/assets/da11dc4b-06ec-4acf-9194-526c11a76ae8)

The Copy Lines function opens a new window where you select the price list from which lines will be copied. This will transfer items and prices to the lines of the new price list. This function allows you to expedite the process of entering new prices. Since the lines also copy prices from the selected price list, you can change prices.

![image](https://github.com/user-attachments/assets/c0f918f7-7972-466c-a20d-ed6296def048)

![image](https://github.com/user-attachments/assets/e6c7f58e-6775-4210-87ae-f0ae995b33e3)

After copying and modifying prices, the status of the price list is changed to active. Every activation of a price list requires a Price Inventory Adjustment.

![image](https://github.com/user-attachments/assets/5e1923f9-a2d1-497a-bd96-6dcf34aa1221)

![image](https://github.com/user-attachments/assets/38f92eec-9c0d-4eed-b1c5-3b873afa8ed1)

![image](https://github.com/user-attachments/assets/b08ec5fc-613b-4e10-bd68-89c16feca922)

If you change the price in an active price list, you will receive a notification at the top of the price list, as shown in the image below.

![image](https://github.com/user-attachments/assets/18cb1409-3d97-4765-8aa3-72fc047003ec)

## 🔹 Apply Sales Price Inventory Adjustment

Apply Sales Price Inventory Adjustment - calculates the retail price calculation for changes in item prices and is located on the sales price lists. Initiating the Apply Sales Price Inventory Adjustment function opens a new page.

![image](https://github.com/user-attachments/assets/e5810275-22b5-4906-afab-3cf3db347cd4)

The new page provides the Sales Price Inventory number that will be posted and takes the code of the price list. When unchecked, the Post option offers a preview of both G/L entry and Value Entry.

![image](https://github.com/user-attachments/assets/e5990c32-556c-4842-b249-de00ede4ee74)

![image](https://github.com/user-attachments/assets/b00d8139-bddf-48f4-b8b9-f8ad618a89e4)

![image](https://github.com/user-attachments/assets/59e94bf2-9442-4e40-96ad-c3fb2f9834de)

When the Post option is enabled, the posting will be executed.

![image](https://github.com/user-attachments/assets/b34899d1-1392-44d0-829d-fe29194158d5)

# 🔶 KEPU Report 

The KEPU is a form mandated by regulations, depicting the financial representation of goods entering, exiting, and remaining in the warehouse. Business Central automatically generates this form based on data from sales price inventory adjustment, sales invoices, sales credit memos, and other documents. To search, enter the KEPU Report.

![image](https://github.com/user-attachments/assets/473de10b-e6d9-4640-afd4-0333f9db0af4)

It is necessary to enter the retail location and filter the posting date.

![image](https://github.com/user-attachments/assets/f810192f-0a41-485c-91de-5288c878ec00)

Clicking on Preview will provide access to the Book keeping Operations and Services, as depicted in the image below.

![image](https://github.com/user-attachments/assets/a91f027f-dbb2-4638-beb3-89f1bec3e6bf)





