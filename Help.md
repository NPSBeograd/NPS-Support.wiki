# Advanced-Manufacturing-Cost-Calculation
Our demo package encompasses transactions that require posting. Through a practical example, our goal is to illustrate how costs are subsequently allocated to different work centers. To enhance and expedite your familiarity with Advanced Manufacturing Cost Calculation, the package contains relevant data. In the following steps, you are required to post several costs to the General Ledger. Costs recorded in the General Ledger can be distributed, and are specifically linked to capacity costs, as detailed in the following text.
1.	Begin by conducting a search for "Purchase Invoice." Within the package, you will find two purchase invoices. One invoice corresponds to the expenses incurred (from vendor NPS) for electricity and other associated costs, while the other invoice is related to the materials utilized in product manufacturing. Both invoices need to be posted in the accounting system. 
In this manner, we have logged the expenses in the General Ledger and acquired the materials intended for consumption during product production.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b8d630b4-c5e4-4ffc-b12a-38c0ef31b575.png)

2.	Navigate to the search bar and enter General Journal. In this page General Journal, you will be required to post the salary cost and depreciation that have been previously entered. After posting journal entry you will receive expenses in the general ledger, related to the capacity costs and work centers.

3.	Work centers have been created within the package. They are set up for product manufacturing, as per our example from the package, as shown in the image below.
![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-3147f1f9-b430-48cd-85ce-6993985ab06e.png)

4.	 Navigate to the search bar and enter Items. In that page, there is a product along with two materials used for its production. The product is accompanied by Production (BOM) and by Routing,  as shown in the image below.

**Production BOM** – status must be changed to Certified.

**Routing** – status must be changed to Certified.

When the status is set to NEW, the use of Production BOM and Routing is not possible.

 ![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-adde8fce-eae5-4a98-bc5c-cd5174e4c863.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-08d05724-b2e8-4c76-8675-7f6a2e065e55.png)

You need to initiate the action Calculate Work Center Calendar at the work center.

_**Note:** The work center calendar calculation is a standard action that you can initiate from the work center page. To execute the calculation, it is essential to create a calendar in the Shop Calendars._ 

_**Calendar** - Shows the sum of the available time for all work and machine centers that are assigned to each work center group. You can view the information by day, week, month, quarter, year, or fiscal period by selecting the appropriate matrix option prior to selecting Show Matrix. You can also view the capacity by any capacity units of measure that you've defined._


![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-82415cbd-3095-4fb0-9316-d6f32ade4d1f.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-ad5eb864-5a2f-4f50-a97f-0ffbd5839628.png)

When you confirm OK, the calendar initialization process is completed.


##  How to create-Prod. Order Report
This report offers valuable insights into the production quantity, the associated material consumption and the level of capacity utilization specific to that quantity. The rows of the report show the quantities produced, the amount of material consumed for that quantity and the capacity utilized for that quantity. 

In the search bar, enter Prod. Order - Detailed Calc.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-f64b7a09-eb93-4443-9e5c-e99a707b940e.png)

**1) Produced Show** - If it's checked, it indicates that the item details will be shown.

**2) Component Show** - If the checkbox is checked, it indicates that material costs will be shown on the report.

**3) Capacity Show** - If the checkbox is checked, it indicates that capacity costs will be shown on the report.

**4) Status** - On the list, you can choose the order status for which you wish to review the details.

**5) No.**  -  Select Production Order 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-bf7cd817-f7ec-48c6-9509-8a555cdc4f5a.png)

This report shows us:

1. The produced quantity per unit of measure.

1. The amount of material consumed for the produced quantity per unit of measure (for example, for a package, one material is in kg, and the other material is in pcs).

1. The amount of capacity consumed for the produced quantity per unit of measure (for example, for a package, it's in minutes).

1. The costs included in production and their proportion (allocated based on the specified percentage in the capacity cost distribution table).

1. The total cost value per work centers.

1. The total value of the produced product.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-9559ef1c-a005-4ff2-8570-f8052df063c3.png)

## How to import Advanced Manufacturing Cost Calculation package
Import the package to familiarize yourself with our Advanced Manufacturing Cost Calculation. This package assists in the analysis of production costs and optimization to achieve greater efficiency, accuracy, and prudent decision-making in the manufacturing environment. 

_**Note:** The package available for import into your system is a demo. This implies that you should import it into an empty environment or a sandbox, and you're welcome to experiment with its functionalities to gain a better understanding for our Advanced Manufacturing Cost Calculation._

In the search bar enter Assisted Setup.
1.	Select the Set Up NPS Manufacturing Management package. 

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-4b964c8a-6d62-495a-93a7-724f3e915114.png)

2.	Accept warning and next.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-674986d4-2165-4b82-8c10-32c127435cb1.png)

3.	Select demo.

![image.png](/.attachments/image-204432fa-b897-44cb-a257-fbe3d49b12bd.png)

4.	Download package.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e90045a4-bae3-4a6d-8492-879705e84baa.png)

5.	It asks the question only the first time you download the package. - Allow Always

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-79fe5358-f208-4f12-8b52-2ca95a1600ab.png)

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-06cc3f4f-c051-4049-b0e3-03f1d9beaf7c.png)

6.	Apply Package and next.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-fa609e67-7eb4-47a8-a1d6-d9c47d97c393.png)

7.	Finish.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-8082af1a-2ac7-4c31-ade1-d8359a27e692.png)

The package will be ready in a matter of minutes, allowing you to resume your work in Business Central.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a3e9056b-d8bf-4c12-af1b-4574a1d9878d.png)

When you've finished following all the steps to import the package, an additional tuning is required under **Company Information → User Experience → Premium,** as shown in the image. Enter Company Information into the search bar.

**Premium Experience**- All the features mentioned in the user documentation for Business Central are designed with the assumption of the Premium experience, implying that these features encompass the entire range of User Experience elements.

![alt](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-98534cae-d42b-432a-be9f-4eae7d5fc4f8.png)