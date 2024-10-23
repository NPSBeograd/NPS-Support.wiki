NPS Sales Price Inventory Value allows you to create and post retail calculations for legal entities primarily engaged in retail. When items are transferred from the wholesale to the retail warehouse, Business Central will automatically generate and post the retail calculation. Additionally, inventory can be directly procured at the retail location, with the retail calculation being generated during the posting of the procurement. This process can be tracked through value entries and general ledger entries.
Retail prices are defined in sales price lists, where you have the option to make adjustments when prices change. We recommend creating a new price list for every retail price change to maintain a history of changes and to keep an overview of previous prices. The calculation will be generated for each sale if the sales invoice includes an item from the retail location whose price is defined in the active price list.

# 🔶 Inventory Posting Setup 

To obtain postings to the general ledger for retail calculations, you need to set up the Margins Account and Calc. VAT Account on the Inventory Posting Setup page.

![image](https://github.com/user-attachments/assets/e6e09de6-39ef-41a8-b2d6-11d105854f14)

Enter Location in the search to get a list of created locations. Clicking on this will create a new location.

![image](https://github.com/user-attachments/assets/f9f78dac-7449-42eb-ac65-dc54c0b444d4)

At the location, it is necessary to assign a No. Series for adjustments and mark it as a retail location. For each retail location, you need to indicate the following in the Retail section:

1.	Retail Location - Specifies wheather Location is used for Retail.
2.	Posted Sales Price Invt. Adj. Nos. - Specifies the Nos. Code linked to Sales Price Inventory Adjustment Report that are posted from a Price List.

![image](https://github.com/user-attachments/assets/6becfa6b-5387-443a-a10e-591436c5971f)
![image](https://github.com/user-attachments/assets/582e5b42-cf27-47b1-9bc6-a2838c5a1f4f)

# 🔶 Sales Price List




