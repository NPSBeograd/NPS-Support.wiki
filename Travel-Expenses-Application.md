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
| [Travel Order Resources](https://github.com/NPSBeograd/NPS-Support/wiki/Travel-Expenses-Application#-travel-order-resources) | Creating and setting of resources used in Travel Order as Relation, Wage and Cost |
| [Traveling Employee (Vendor)](https://github.com/NPSBeograd/NPS-Support/wiki/Travel-Expenses-Application#-traveling-employee) | Here is described creation of an employee sent on a business trip, which was done by using _Vendors_ |


## 🔹 Travel Expenses

This functionality provides updating expenses on travel in real-time. Using this extended functionality allows users taking pictures of bills incurred during the business trip. Instead of storing them in physical form, now you can attach them to the travel order they referring to. I the following topics will be described complete usage of travel orders in Business Central.

 In This Section

| Feature | Description  |
|--|--|
| [Travel Expense Setup](https://github.com/NPSBeograd/NPS-Support/wiki/Travel-Expenses-Application#-travel-expense-setup) | Here is described necessary setup of Travel Expense functionality |
| [Travel Expenses Functionality](https://github.com/NPSBeograd/NPS-Support/wiki/Travel-Expenses-Application#-travel-expenses-functionality) | Functionality that provides taking photo of bills, invoices using Business Central mobile application |
| [Manage Travel Document Approval](https://github.com/NPSBeograd/NPS-Support/wiki/Travel-Expenses-Application#-manage-travel-document-approval) | Here is described the process of reviewing and approving submitted travel expenses |

## 🔹 Travel Order Documents

Travel order functionality enables us to create travel orders before going on a trip, enter any costs and daily allowances, post, calculated the tax amounts and print of Travel Orders.
I the following topics will be described complete usage of travel orders in Business Central.

 In This Section

| Feature | Description  |
|--|--|
| [Creation of Travel Orders](https://github.com/NPSBeograd/NPS-Support/wiki/Travel-Expenses-Application#-creation-of-travel-orders) | Here is described creating of Travel Orders documents and calculating the daily allowances based on routes of the business trip |
| [Posting Prepayments](https://github.com/NPSBeograd/NPS-Support/wiki/Travel-Expenses-Application#-posting-prepayments-for-travel-orders) | Functionality that provide to post prepayment for Travel Orders |
| [Releasing, Posting and Reversing Travel Orders](https://github.com/NPSBeograd/NPS-Support/wiki/Travel-Expenses-Application#-releasing-posting-and-reversing-travel-orders) | Here is described working with Travel Order Documents and how the status of a Travel Order can be changed |
| [Tax Calculation of Travel Orders](https://github.com/NPSBeograd/NPS-Support/wiki/Travel-Expenses-Application#-tax-calculation-of-travel-orders) | If the region of business require wages above particular amount has to be taxed, this functionality provides that |
| [Travel Order Reporting](https://github.com/NPSBeograd/NPS-Support/wiki/Travel-Expenses-Application#-travel-order-reporting) | This functionality provides printing a Travel Order as Travel Order Calculation and Travel Order Form. |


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

Cost adjustment refers to the adjustment of expenses related to business travel, such as accommodation, meals, and other trip-related costs.

![image](https://github.com/user-attachments/assets/e875b1f7-32eb-4e41-9a76-956a842277ab)

- **Type** - select _Cost_ in this field.
- **Description** - enter the name of the cost here.
- **Not Post to GL** - by placing a check mark on this field the system will not post a specific travel cost through the general ledger, but will only take the cost for travel order statistics. The same cost will not appear as the difference for payment to the employee. This functionality is used when there are costs that are paid by bank transfer and are already calculated on invoices (eg. air transport or card payment).
- **Bal. Account Type** – Specifies the bal. account type (G/L Account, Bank Account) that will be used when posting expenses on the travel order. If the expenses are paid by card, they are posted using a predefined contra account (e.g., company MasterCard), and not as a liability to the employee. In this way, each expense gets the appropriate counter-entry because it allows the separation of: which expenses are charged to the employee, and which to the card. This ensures accurate and complete posting of all business travel expenses.
- **Bal. Account No.** – Specifies the number of the balancing account.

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




## 🔹 Travel Expenses Functionality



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


# 🔶 Travel Order Documents

## 🔹 Creation of Travel Orders

 1. Create New Travel Order
By searching for the term _Travel Orders_, the list of Travel Orders will be open. Created Travel Orders can be open with double click on the row, or by choosing the function _New_ a Travel Order will be created.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-79b19fd5-6ac7-4d04-9d1a-5e0b7483ea31.png)

The fields on the Travel Order card will be explained below:

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-716079fe-433a-4362-b472-085da6e5989b.png)

 **Tab General**
- **No.** - the system assigns travel order numbers automatically from the defined No. Series.
- **Status** - this field shows status of the Travel Order. It can be: _Open, Issued, Pending Approval, Pending Prepayment, Posted, Reversed_. The status depends on what has been done travel order.
- **Vendor No.** - the employee number who is sent to a business trip. When the employee number is selected, the system automatically transfers to the travel order the dimensions entered for specific employee.
- **Name** - full name filled in automatically by entering the employee number.
- **Address** - filled in automatically by entering the employee number.
- **Document Date** - the system enters the date when the document was created (processing date).
- **Posting Date** - this field is filled in when the document is being posted.
- **Posting Description Codes** - here could be selected _Travel Order_ as the description code, so system will fill in the posting description automatically.
- **Posting Description** - filled in automatically by selecting the posting description code, but it remains editable according to needs.
- **Travel Purpose** - should be entered manually, as text.
- **Planned Travel Start** - planned date when the employee should travel. This field doesn't have to represent when the trip really started and it is for informational purposes only.
- **Planned Travel End** - planned date of the employee's return from the business trip. This field doesn't have to represent when the trip really ended and it is for informational purposes only.
- **Vehicle Type** - transport type which is chosen on a business trip. It can be: _Official Car, Private Car, Fellow Traveler, Bus, Train, Plane, Taxi_.
- **Registration Number** - registration number of the official car license plates, if is used that type of transportation for the trip.
- **Currency Code** - this field determines currency code of the travel order. If the value is provided here, on posting the system will throw error if in travel order lines is defined currency other then the value here or LCY (local currency). If you omit this field, the system will allow posting of travel order lines with different currencies. 

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-eaccc01f-a65a-4bad-a911-c1f2f4e0cb44.png)

 **Tab Lines**
In the rows, the relations are filled first. It is possible to put several routes in one travel order, if there is one employee that travel through several countries on business trip. Also, it's necessary to enter the date and time for each route when the employee left and the date and time of the end of the trip on that route. Based on the entry of the date and time, the system automatically calculates how many hours is spent on the trip and wages for it. Here's the right way to fill in the rows on a travel order:
- **Type** - here select the type of the row and you can choose: _Cost, Wage or Relation_.
- **No.** - is automatically filled in by selecting the Type.
- **Description** - enter a more detailed description of chosen type. If a _Relation_ is selected, different routes can be specified in the description (Dubai, Belgrade - Dubai, Belgrade - Border, Border - Vienna, etc.).
- **Travel Starting** - in case of the Type _Relation_ here can be defined when the trip really started for this particular route.
- **Travel Ending** - in case of the Type _Relation_ here can be defined when the trip really ended for this particular route. Also, if fields Travel Starting and Travel Ending are defined system will calculate the Quantity for the _Relation_.
- **Unit of Measure** - enter the Unit of Measure for the selected row type.
- **Currency Code** - the Currency Code should be entered depending of the country where an employee is traveling. If the field is left blank, the system automatically takes the LCY as currency.
- **Unit Price** - enter the price per unit of measure. If the type is _Relation_, the price should be left blank.
- **Quantity** - enter the number of wages to be paid or days of an accommodation. When the Type of the row is _Relation_, it's not necessary to enter the quantity, the system will automatically count the hours spent on a business trip.
- **Amount** - the system calculates the amount, and it's obtained by multiplying the values ​​in the Quantity and Unit Price fields.
- **Amount (LVT)** - in this field the amount is converted and showed in the local currency
- **Discount Code** - if there is a daily allowance reduction for included meals, it can be chosen a combination of meals on the basis of which the reduction of the daily allowance will be calculated.
- **Invoice No.** - in case of travel expenses which doesn't have Paid by Employee field set to true, to have accurate statistics, this field should be filled with the incoming invoice number to which this record refers.
- **Discount Code** - discount on wages based on the provided breakfast, lunch, and dinner can be done by choosing defined Travel Order Discount from list in this field. The field _Line Discount %_ will be validate from this field automatically.

 Create Expense from Resource No.

To create expense from entered number of resource on the travel order line the option on Travel Order Setup _Create Expense from Resource No._ should be set to true.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e20bf931-1348-48bc-8b5a-d21ec423baf8.png)

With this option checked you can create an expense by entering any resource no. on the travel order line you would like. The system will ask to create new expense or select existing one.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-1a96ba11-d00e-4db8-9683-e28d7d89f3e5.png)

If you choose to create a new expense card for your resource code, you will be asked to choose resource template in case you have any defined in **Travel Order Resource Templates**, otherwise the blank resource card will be open.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-9d6718d4-9c4c-4491-b888-2bc4cb38d594.png)

2. Wage Calculation Functionality

1). When rows with Relations are defined, the action can be initiated to calculate wages. On the Travel Order under the Functions click on the _Calculate Wage_ action.


![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-34f184fe-6527-4f0d-9c76-d72a44f1af33.png)

2). The system will automatically calculate and add a row to tab Lines for each pre-defined Relation.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-3f0c2e6d-8667-4070-a21a-1103e901c8f5.png)

3). And only after wages has been calculated, the costs should be entered in the Travel Order Lines.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-9e42f5d4-26e8-43e2-a4d1-1642a71e8962.png)


## 🔹 Posting Prepayments for Travel Orders

 _Setting up Prepayment_

At the Travel Order Setup card can be found _Apply Different Posting Group_ and _Default Prepayment Posting Group_. To be able to post a prepayment and connect it with a Travel Order, it's necessary to set this fields. 
Set _Default Prepayment Posting Group_ to desired posting group you want to use when posting a Prepayment. This field is useful if you need the group for posting to be different for posting prepayment for traveling employees. Remember, this field will affect prepayments for **_Traveling Employees_** only.
Set _Apply Different Posting Groups_ field to _true_, so to be able to apply prepayment along with posting of Travel Order.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-766059e2-dadb-4ec4-a2b1-69db61f23f38.png)



 _Posting Prepayments_
There are two ways of posting prepayment for Travel Orders: posting through electronic payment and posting right on the Travel Order. The following will explain both ways.

 _1. Posting Prepayment Through Electronic Payment_

Search for the term _General Journal_ at the search bar. When you choose a batch and template for the journal, the fields should be entered for the particular travelling employee. When _Account Type_ is set to Vendor, you will be able to see _Travelling Employee_ from the list at _Account No._ field. Then, it is necessary to select the filed _Prepayment_ to _true_. After selected the right Vendor as Travelling Employee and selected _Prepayment_ field to _true_, the system will transfer _Posting Group_ from _Default Prepayment Posting Group_ field on Travel Order Setup.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-641105fb-5c4b-446c-ad23-d591924b40ed.png)

When all is set, post the journal.

 _2. Posting Prepayment from Travel Order_

While creating a Travel Order, there is also a possibility to post prepayment for that particular Travel Order right away. Under _Actions_ on Home tab click on the _Post Prepayment for Travel Order_.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-591df6eb-3d68-4303-b7d3-a6914b800cb0.png)

The request page will be presented with fields to enter for prepayment. For this prepayment Vendor number (Travelling employee number) and Document Number are taken from the current Travel Order document. _Balance Account Type_ is set to _Bank Account_.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-d8cc35ed-7f06-4287-89db-ca541f33193a.png)


After filling in all necessary fields for your prepayment, by clicking on _OK_ the journal line is posted. The _Approved Amount_ is updated on the Travel Order Header with posted amount as well as _Currency Code of Approved Amount_. The posted prepayment will be automatically marked for applying with Travel Order Document Number as well. After this action no further action is needed to apply current Travel Order with the prepayment. So with posting of the Travel Order, these two amounts will be applied.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-c50290f0-7fe8-474f-8fc9-0dac5b97f674.png)


 _Applying Prepayment_

Like it is said above, the prepayments posted from Travel Orders will be marked with _Applies-to ID_ automatically. In case a prepayment is posted through electric payment marking of it should be done in the following way:

If the employee already received some amount in advance , to enter type and number of the closing document on the _Actions_ tab click on _Functions_ and then _Apply Entries..._ button. 

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-1b1ded22-acc8-49f2-9107-9469e49432d3.png)

Then the page will open where the desired payment can be marked with the document number. It is necessary to position on the row with the right payment and then click on function _Set Applies-to ID_ for assigning Travel Order Number as _Applies-to ID_.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-a8d530cc-a638-4b3c-bb00-b28becd3dc49.png)

After assigning ID to apply, the entry is showed as in the picture below. After that, the button _OK_ should be clicked and then we are done with process of assigning _Applied-to ID_.





## 🔹 Releasing, Posting and Reversing Travel Orders

### Releasing Travel Order

To release a Travel Order, you need to select _Release_ function from tab _Actions_.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-fd305085-9797-4082-9e29-6ab982abca6b.png)

After the Travel Order is released it can be _Reopen_. The function _Reopen_ is also on the _Action_ tab. 

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-fa84a4a7-8743-4533-ac4f-8b936cce500d.png)

### Posting Travel Order

When all the data have been entered, the travel order can be posted.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-718baf03-aea7-4318-9e03-8659afbed506.png)

Posted Travel Orders can be found when search for the term _Posted travel orders_ at the search bar. Travel Orders with status _Posted_ and _Reversed_ will be shown in the list. 

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-4e19e491-0ee8-408a-86bc-48b2029bc637.png)

By double clicking on the row with the Travel Order, the document card will be open with status _Posted_.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-3eda4f18-f946-49f2-b49f-467de9ed710f.png)

### Reversing Travel Order

To reverse posted Travel Order, find desired posted Travel Order to reverse from the _Posted Travel Orders_ list. On the _Correct_ tab can be found _Reverse_ action. The same action is on Posted Travel Order card under the _Process_ tab.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-60e3b678-54ab-48f1-905f-1459c0630c4e.png)

After selecting OK on running this action the posted Travel Order will be _Reversed_ and in the list of _Posted Travel Orders_ will have changed _Status_ field to _Reversed._



## 🔹 Tax Calculation of Travel Orders

If the region of business require wages above particular amount has to be taxed, the tax calculation provides that. This feature finds wage amounts according to the setup and filters you choose, and fill in the General Journal with the lines of calculated amounts. The whole process is described in the following.

_ Setting up amounts_


On Travel Order Setup page under _Tax_ tab you can find fields for setting up wage amounts that has to be taxed. By running the calculation report, explained in the following, every wage amount on a Travel Order which is above these amounts on Setup page, will be taxed.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-41654e62-739f-4789-921c-b99b5bca62bd.png)

- **Wage Exception Amount (LCY)** - here enter the wage amount above which tax will be calculated.
- **Wage Exception Amount(ACY)** - fill in this field with the amount in additional currency if needed.
- **Default Exception Amount Currency** - in case you defined the amount in additional currency, the _Exception Amount Currency Code_ should be defined in this field.
- **Calculation Account No.** - fill in the account number on which calculated amount should be posted.
- **Balance Account No.** - enter the balance account number for posting as well.


 _Running the Calculation_

There are two ways the calculation can be run. By searching for it at the search bar and from opened General Journal. Both ways are explained in the following.

1.  Calculation Running from the Search

Search for the term _Tax Calculation for Travel Orders_ at the search bar, and then click on the report. The request page will be run first with needed information. The fields are explained below. 

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-f176759b-c2bd-4f4d-a3a5-6281e5b2d016.png)

- **Document No.** - this field should be filled in with the Document Number for creating of _Journal Lines_ for calculation. If you omit this field, the system will create Document Number from Number Series of the selected _Batch Name_. 
- **Journal Template** - select the Journal Template for creating _Journal Lines_.
- **Batch Name** - select the Bach Name of the selected Template.
- **No.** - fill in the Travel Order Number if you want to calculate the tax amounts for particular Travel Order.
- **Posting Date** - enter the date of posted Travel Orders for which you want to do the calculation. Here can be entered specific date of posting or date rage.

After filling in the required information click on the _OK_ button, the _General Journal_ with calculated lines will be open.

2.  Running Action on General Journal

At the search bar type for _General Journal_. Click on the result to open the page. When choose suitable Template and Batch, under the _Actions_ tab you can found _Travel Order_ group. Select the group and then _Tax Calculation_ action.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-b280e4b8-5166-4bc9-a38f-d14d216e9495.png)

If there are lines created in the process you will get the _Successfully message_.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-024e7b6c-1595-4905-9a1a-a32fd7dddbe4.png)

Then you can post journal lines from _Post/Print_ tab, by clicking on the _Post_ action.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-e400c8d2-08a8-48af-bbe7-f088d853dce5.png)

Searching for _Posted Travel Orders_ term in the search bar will open the list of _Posted Travel Orders_. You can see information if the tax amounts are calculated for the Posted Travel Order in the _Calculated Tax Amounts_ field.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-5eaa59dd-4bed-4dba-97a2-3883749ca3b4.png)

By clicking on the row with the Posted Travel Order and opening the card, there is information as well. You will find _Calculated Tax Amount_ field on the header.

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-12c60890-2e1b-40f3-b955-28b50a3aa0f8.png)

Once calculated Travel Order will no longer being processed in the Tax Calculation.


## 🔹 Generating an XML File for Electronic Submission of Travel Order Tax

The functionality allows you to create the PPP-PD form in XML format, which can be imported to the government message portal for travel expense tax reporting. The following fields need to be filled out for the supplier:

1. Telex number - Employee's community code.
2. Registration No - Employee's identification number.

![image](https://github.com/user-attachments/assets/1b89c370-6925-4d8a-9514-b1dc05d84df3)

The XML file export is initiated from the list of posted travel orders. On the list, go to the Actions function -> Export Tax to XML.

![image](https://github.com/user-attachments/assets/02b9f960-484a-4ebc-9db6-66c8011648a1)

A page will open for entering the following fields so they can be transferred to the XML file:

1. No.:Displays the travel order number if only one order is selected in the list of posted travel orders. If multiple orders are selected, the Number field will not be visible on the page.
2. Calculation period: You must enter the calculation period, e.g., 01.05.2025..31.05.2025
3. Payment date: Enter the payment date.
4. Community code of the company: You must enter the code of the municipality where the company is headquartered.
5. Income type code: This code enables automatic recognition of the type of income being paid. It consists of nine digits. For travel expense payments, when the employee is in an employment relationship, code 101110000 is used.
6. Payer type: A value from 1 to 7 is selected and entered manually:
- Legal entity not financed from the budget (number 1)
- Legal entity financed from the budget (number 2)
- Entrepreneurship (number 3)
- Entrepreneur (number 4)
- Natural Person (number 5)
- Army of the Republic of Serbia (number 6)
- Agricultural Holding (number 7)

![image](https://github.com/user-attachments/assets/3c0c15a6-1d73-4d5e-8322-3b48a7b00d87)

By clicking OK, an XML file will be created, which can then be imported to the Tax Administration portal for submitting travel order-related tax declarations. In the list of posted travel orders, we also have a field that shows whether the XML has been exported.

![image](https://github.com/user-attachments/assets/4d2701e8-1463-4dee-992f-658d91435fb2)


**Note: **The XML file will be successfully uploaded without errors only if the names of suppliers or employees are entered using either Latin or Cyrillic script. It is important that the names of foreign nationals do not contain characters that are not part of the Serbian alphabet, as this may cause an error when uploading the file to the Tax Administration’s portal.


## 🔹 Travel Order Reporting


This functionality provides Travel Order Calculation and Travel Order Form for entering information by employees.

 _Travel Order Calculation_

Type in the search bar _Travel Orders_. On the open list click on the Travel Order Document Number to print the report. At the _Report_ action tab select _Travel Order Calculation_. The same way the report can be printed from _Posted Travel Order_. This report shows all expenses that employees had on business trip in local and foreign currency (if he was travelling abroad).

![image.png](https://github.com/NPSBeograd/NPS-Support/blob/main/.attachments/image-386bcffa-d872-4d04-8a4d-a80b56b8bbad.png)

![image](https://github.com/user-attachments/assets/4686b961-6f61-4e48-94b2-7b0d965dc7b2)

Show Costs Without Refund – Specifies whether costs without refund will be displayed on the settlement.

1. When Show Costs Without Refund is enabled – When reviewing the travel order calculation, all costs will be displayed. However, those marked as Yes in the Costs Without Refund column will not be included in the total amount payable to the employee. These costs are not reimbursed because they were paid directly by the company (for example, using a company card) and have a predefined balancing account. Therefore, they do not represent a liability to the employee.

![image](https://github.com/user-attachments/assets/6f76ef1f-7ade-4306-a777-9a76c9395da3)

2. When Show Costs Without Refund is not enabled – such costs will not appear in the travel order calculation at all.

![image](https://github.com/user-attachments/assets/53dc4657-9f7e-4242-9c21-d878c2ee5cb6)


  _Travel Order Form_

Type in the search bar _Travel Orders_. On the open list click on the Travel Order Document Number to print the report. At the _Report_ action tab select _Print_. This is a report that is printed before going on a business trip that an employee should fill in with expenses during a trip. Based on that a responsible person should enter the information at _Travel Order_.

![image](https://github.com/user-attachments/assets/187db43d-b4a2-4a66-bf66-1d8b0b9dd3e6)

![image](https://github.com/user-attachments/assets/06327ed5-ca59-4728-a5da-d25ab65680de)

![image](https://github.com/user-attachments/assets/7bacaa75-ad06-4ad4-9810-a15b6fcf74da)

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




