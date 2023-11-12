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



## 🔹 Traveling Employee

For the best Travel Order functionality all employees sent on a business trip should be created as Vendors. One step separates creation of employee for Travel Order from standard Vendor creation.

 1. Setting up Vendor Posting Group

Type _Travel Order Setup_ keyword in the search bar. The following picture represents the card page that will be open after the search. In order to differentiate traveling employee from real Vendor _Vendor Posting Group_ should be entered, the same Vendor Posting Group must be set on a Vendor card as well (like e.g. in the following pictures).


![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-4cbfaea5-3edc-45a7-928a-cde99dda6fa5.png)


Search for _Vendors_ term at the search bar. After the Vendor list is open, by clicking at the function _New_ on the top bar, the traveling employee information can be entered. Field _Vendor Posting Group_ at the Invoicing tab has to have the same value as the field at _Travel Order Setup_ page, like in the previous picture. Fill in the rest of _Posting Details_ that are needed. _Gen. Bus. Posting Group_ and _VAT Bus. Posting Group_ will be transferred to the Travel Order when you choose an employee.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-567d5642-a038-4d05-84ec-761074de4043.png)


# 🔶 Travel Expenses


## 🔹 Manage Travel Document Approval

The travel employee can update the travel order opened for that trip and for that particular user. After submitting the travel expenses on the trip by employee who is travelling, the responsible person has to check and then approve them. The process of approving can be tracked trough the Status field on header of the travel document.

When an expense is updated, the document will change status to the _Pending Approval_. This status does not allow posting of the document nor editing it (except continue submitting travel expenses trough form by travel employee).

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-dd987036-f72e-47a2-b9ae-e6f7d31956cf.png)

The row is created with the information provided in the form. Likewise, the photo of the travel expense bill will be uploaded trough standard Microsoft _Incoming Document_ module. The number and access to the Incoming Document is in the _Incoming Document Entry No._ filed on Travel Order Lines.
To approve the whole Travel Order, the standard approval of each Incoming Document connected to the rows is needed. 

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-24e9e3c4-1c39-4403-a916-1c4c2815852f.png)

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-1a5ca83b-b07b-4610-aa7b-f4cbd874a4d5.png)

On approving of the document, the status will change to Released. Now the posting of the document is possible.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5f7407ae-1fe1-48ad-8f6e-2fe42ca1cf16.png)


 Working with Incoming Documents on the Travel Order

By positioning on the row you can find under the Incoming Document action group several actions. 

The _Remove_ action will be enabled if an incoming document is attached to the current row. By choosing this action attached Incoming Document is possible to disconnect from the row. 

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-2e63624c-3f75-4744-8691-1e4413dfbeb2.png)

_Create from file_ and _Select_ could be used instead of Travel Expense mobile functionality. If you already have a bill or invoice in electronic form on your computer locally or imported in Business Central as incoming document, it can be attached to the row directly.

_Select_ will open dialog for selecting incoming document from list and _Create from file_ will import the file from local machine to Business Central and then attach it to the row.

On the header of the document under _Incoming Document_ action group there is the action _View_. Run this action and all incoming documents attached to rows will be listed.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-c27d7fef-54be-46c5-b522-7c7ebbdf5bb6.png)

 
## 🔹 Travel Expense Setup



The prerequisites for using the functionality are:
- the travel employee should be able to use Business Central mobile application (to have an assigned permission set, at least _Team member_)
- assigned **_NPSTRO Travel Member_** permission set

_Note: The permission set _NPSTRO Travel Order_ gives full access to the rest of the Travel Order functionality (except Travel Expense mobile submitting)._

To assign the necessary permission set search for _Users_. By choosing the user you want to have an access the User card will be open. Under tab _User Permission Sets_ you can assign _**NPSTRO Team Member**_ as showed with the following example.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-62dc4052-3c5e-45c6-bc43-6e5614cd3ef8.png)

Traveling employee to be able to see and update the travel document (order) on the Business Central mobile application, the document should be released and on header should be set for which specific user the document is opened for.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-ab5d6620-20c1-4356-a7e7-f192ea6d0fe6.png)




## 🔹 Travel Expense Setup



After the necessary setup, the employee's travel orders will be visible on the role center.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-17f73328-b11d-4060-aab6-564e57d97570.png)

To preview the travel order click on the cue that represents the number of documents that are open and released for the user.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a70d5660-a1fb-458f-8bf4-59fda9a5d510.png)

To submit travel expense as a photo of a invoice click on the cue _Create Travel Expense from Camera_.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-f4098a2f-3cd5-4cd1-abb7-cf67a27cf68c.png)

After taking photo of a bill using your device camera and click on OK button, the form for entering expense details will be open. If there is more then one travel order released for that user, in that case before form is presented the system will ask for which particular travel order travel expense is being created.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-8bff0190-48b7-428f-9505-8c1712d3a4c8.png)

- **No.** - this field specifies the travel expense code. If the traveling employee know the exact code of the expense being submitted it can be selected from the list or if the expense code is unknow omit this field.
- **Travel Expense Description** - this field will be updated if you choose travel expense no. Otherwise this filed should be filled with the description of the expense, so the reviewer will easier define travel expense no.
- **Currency Code** - if the bill amount is expressed in currency other then local currency, by selecting this filed the user will be able to choose from the currency list.
- **Paid by Company** - the user enters amount that is paid by company (business card). The purpose of the field is to have right and precise information about occurred costs. Amount entered here will not be paid back to the employee, because the company has already paid with its own funds.
- **Paid by Employee** - here you should enter the amount that is paid by employee and that needs to be paid back to him after the business trip. _Paid by Company_ and _Paid by Employee_ can be filled in the same time. 
- **Comment** - this field is for additional information that the employee would want to enter. After submitting the form this comment can be found in the _Related information_ , under _Comments_ action in the travel order subform for particular row that is being created.

After you enter and check all information, you click on the check mark. By clicking this for each amount that is entered the row will be created. If you filled _Paid by Employee_ amount then the row in the travel order will be created with the field _Paid by Employee_ set to _true_. If you provide information in the field _Paid by Company_, then the row in the document will be created with the field _Paid by Employee_ set to _false_. If you provide information in both fields on the travel expense form, two rows should be created in the document. The rows will have the same info in No., Description, Currency Code and Comment fields, but the field Amount and Paid by Employee will have different values.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-0280325c-6086-4652-b1bb-3374861acaae.png)





