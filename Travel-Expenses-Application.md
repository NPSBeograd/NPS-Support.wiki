# 🔶 Overview

Due to the lack of functionality in the Base Code for this particular area, we developed the Travel Orders application. It covers functionalities that are useful when comes to travel order evidence of your employees.


## 🔹  How to import Travel Expenses package

To become acquainted with our Travel Expenses Application, you have to perform a package import. This will allow you to receive specific data based on the package you choose to import. Further details are elaborated in the subsequent text.

_**NOTE:** To avoid replacing your settings within your production environment, it is advisable to use an empty environment or sandbox for package imports. This precautionary measure is due to the fact that the imported package contains data that could potentially substitute your own data and configurations._

The process of importing a package is straightforward and involves just a few simple steps. You can import the package using the function accessible through a search in the assisted setup. The instructions below will guide you through the essential steps.

1. When you're on the Assisted Setup page, select the package.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-898a2f41-18c0-4164-87b7-3f760ddd14ba.png)

2. Accept warning and next.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-2f8f6cd1-f1a8-41d1-97b7-88f26b5ba39d.png)

3. Select type of data (Setup Date Only, Complete Sample Data), and next.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-3d630d54-bab1-479c-a929-7e41059f9a72.png)

**Setup Date Only** - It only includes data with the settings.

**Complete Sample Data** - It includes data with the settings and data for created vendor, chart of accounts, and posted documents. In the General Ledger, you'll find posted transactions.

4. Download package 

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-71d7a5eb-3cf5-4627-8c57-b68fa97e2941.png)

5. It asks the question only the first time you download the package. - Allow Always

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-4cd2bb2b-1b7e-4a4f-90b9-11fe698226ff.png)

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-827871fd-ab39-4ae8-acf1-91da70f1617c.png)

6. Apply Package and next.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-701f823d-9260-43cc-85a8-0b42f4c55c6b.png)

7. Finish

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e19f668d-55e8-4c17-9440-190b2652112f.png)

The package will be ready in a matter of minutes, allowing you to resume your work in Business Central.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a3e9056b-d8bf-4c12-af1b-4574a1d9878d.png)

When you've finished following all the steps to import the package, an additional tuning is required under **Company Information → User Experience → Premium**, as shown in the image. Enter Company Information into the search.

**Premium Experience-** All the features mentioned in the user documentation for Business Central are designed with the assumption of the Premium experience, implying that these features encompass the entire range of User Experience elements.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-976e1556-72d1-4231-8282-35a10be6c42a.png)

**Welcome to the Travel Order application!**

If your role in Business Central is set to Accountant or Human Resources, after installing the Travel Order application you will be able to see the Welcome banner, until you dismiss it.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-3e4df1d4-5d29-416b-a7dd-570402b2ebd2.png)


## 🔹 How to setup Travel Order Setup

 Setting Numeric series

First of all setting numeric series is necessary so Travel Order functionality could work properly. Typing the keyword _Travel Orders Setup_ in the search field will open the view presented as in the picture
under. Set _Travel Order Nos._, _Travel Order Resource Nos._ and _Travel Order Source Code_. 


![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-21ea873c-1a9f-4832-934d-3098a7dfc3a6.png)

In the following topics will be explained the rest of important settings for Travel Orders:

|  Feature | Description |
|--|--|
| [Travel Order Resources](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/282/Travel-Order-Resources) | Creating and setting of resources used in Travel Order as Relation, Wage and Cost |
| [Traveling Employee (Vendor)](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/283/Traveling-Employee) | Here is described creation of an employee sent on a business trip, which was done by using _Vendors_ |


## 🔹 Travel Expenses

This functionality provides updating expenses on travel in real-time. Using this extended functionality allows users taking pictures of bills incurred during the business trip. Instead of storing them in physical form, now you can attach them to the travel order they referring to. I the following topics will be described complete usage of travel orders in Business Central.

 In This Section

| Feature | Description  |
|--|--|
| [Travel Expense Setup](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/326/Travel-Expense-Setup) | Here is described necessary setup of Travel Expense functionality |
| [Travel Expenses Functionality](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/327/Travel-Expenses-Functionality) | Functionality that provides taking photo of bills, invoices using Business Central mobile application |
| [Manage Travel Document Approval](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/329/Manage-Travel-Document-Approval) | Here is described the process of reviewing and approving submitted travel expenses |

## 🔹 Travel Order Documents

Travel order functionality enables us to create travel orders before going on a trip, enter any costs and daily allowances, post, calculated the tax amounts and print of Travel Orders.
I the following topics will be described complete usage of travel orders in Business Central.

 In This Section

| Feature | Description  |
|--|--|
| [Creation of Travel Orders](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/279/Creation-of-Travel-Orders) | Here is described creating of Travel Orders documents and calculating the daily allowances based on routes of the business trip |
| [Posting Prepayments](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/280/Posting-Prepayments-for-Travel-Orders) | Functionality that provide to post prepayment for Travel Orders |
| [Releasing, Posting and Reversing Travel Orders](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/285/Releasing-Posting-and-Reversing-Travel-Orders) | Here is described working with Travel Order Documents and how the status of a Travel Order can be changed |
| [Tax Calculation of Travel Orders](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/287/Tax-Calculation-of-Travel-Orders) | If the region of business require wages above particular amount has to be taxed, this functionality provides that |
| [Travel Order Reporting](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/289/Travel-Order-Reporting) | This functionality provides printing a Travel Order as Travel Order Calculation and Travel Order Form. |


# 🔶 How to setup Travel Order Setup


## 🔹 Travel Order Resources

**Setting Travel Order Resources**

Search for _Travel Order Resources_, by opening the list you will be able to choose wage, relation or cost to set up. 

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-9944e320-27fa-418f-90e6-785908c6a21d.png)

If any Travel Order Resource Template exist in current company, when you are starting with creating Travel Resource, the system will show dialog for choosing right template for your needs.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-10e7423d-22ff-487f-8447-abc7416501e7.png)

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-4d77c121-dd3d-4464-abe4-2c622869a185.png)

In case no template is selected and dismissing the page, system will ask for opening the blank resource card.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-ee21cba8-631a-4821-b86f-502b9f95ae35.png)


 **1. Setting Travel Order Relation**

Relation setting refers to the business trip route. To calculate wages automatically, it is necessary for each type of wage (eg. wage for Italy or for Austria) that exist an open relation with the same currency and country code as wage that refers to that relation.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5421fe88-2b4e-492e-8e86-79448e6b9498.png)

- **Type** - select here Relation.
- **Description** - enter the name of the relation.
- **General Posting Group** - in this field select posting group for the relation.
- **Unit Measure** -in this field in case of relation creation should choose H.

The rest of the fields on resource card should be filled in the same way as explained in the wage setting, noting that Quantity per Unit of Measure and Half Quantity per Unit of Measure should be entered as in the example above.

 **2. Setting Wage**
To be able to create a wage for Travel Orders, click on the function _New_. The new empty card of Travel Order Resource will be open.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-125a5001-3edd-4f94-ad5b-abec57cdf29a.png)

To create wage, on the Travel Order Resource card the fields should be filled in the following way:

- **No.** - this field is automatically filled in and the next available number from the defined numeric series is assigned.
- **Type** - this field is for making choice whether is it wage, relation or an cost.
- **Description** - description of the selected resource type.
- **Valid From** - the effective date of the setting.
- **Valid To** - the end date of a wage. In case the end date doesn't exist, leave the field blank.
- **General Product Posting Group** - select a general posting group for a wage from the list.
- **VAT Product Posting Group** - select the VAT product posting group from the list.
- **Calculation Cost per Unit** - available choice for this field is _Unit_ or _Time_, depending on which one unit of measure is used for cost calculation. For wages and relations it's necessary the Calculation Cost per Unit to be _Time_.
- **Unit of Measure** - unit of measure for wage calculation (H).
- **Quantity per Unit of Measure** - in this field should be the number as an hour limit for wage calculation. For wages should be entered 12 hours (if the employee spent on the road 12 hours, one whole wage will belong to him).
- **Half Quantity per Unit of Measure** - here enter the minimum hours for the half of the daily allowance to be paid. In the example from the picture, the worker will be paid an half wage for spending on the trip between 8 and 12 hours a day, and full wage for over 12 hours.
- **Currency Code** - the currency code for calculating the daily allowance on a business trip. If this field remains unfilled, the currency is assumed to be LCY. For automatic wage calculation feature the currency code and the country code entered on the wage must be the same as on the route which represents that country.
- **Country / Region code** - select the destination country code.
- **Comment** - clicking on this link field the comment entry form will be open.
- **Blocked** - by checking this box, it's not possible to use the blocked travel order resource.
- **Unit Price** - enter the amount of half wage on a business trip (in order to be calculated correctly: the half wage is from 8 to 12 hours).
- **Search Description** - the field is filled in automatically by entering Description field.


 **3. Setting Travel Order Cost**

Cost adjustment refers to the adjustment of the costs of accommodation, food, as well as other costs incurred on a business trip.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-ff1ad4cb-9ce2-4c6e-ae7f-ee41c245d410.png)

- **Type** - select _Cost_ in this field.
- **Description** - enter the name of the cost here.
- **Not Post to GL** - by placing a check mark on this field the system will not post a specific travel cost through the general ledger, but will only take the cost for travel order statistics. The same cost will not appear as the difference for payment to the employee. This functionality is used when there are costs that are paid by bank transfer and are already calculated on invoices (eg. air transport or card payment).

The rest of the fields on resource card should be filled in the same way as explained in the wage setting, noting that Quantity per Unit of Measure and Half Quantity per Unit of Measure should be entered as in the example above.









 