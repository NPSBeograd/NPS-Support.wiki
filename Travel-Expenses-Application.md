# Overview

Due to the lack of functionality in the Base Code for this particular area, we developed the Travel Orders application. It covers functionalities that are useful when comes to travel order evidence of your employees.


| Feature | Description | Release |
|--|--|--|
| [How to import Travel Expenses package](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/366/Package-import) | The package import will furnish you with the required data for continued operations | 20 | 
| [How to setup Travel Order Setup](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/278/Travel-Order-Setup) | Description of basic steps to follow for completion of functionality setup  | 20 | 
| [Travel Order Documents](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/281/Travel-Order-Documents) | Here is described creation of a travel order, tax calculation and posting | 20 | 
| [Travel Expenses](https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/324/Travel-Expenses) | Here is described creation of a travel order, tax calculation and posting | 20 | 


https://dev.azure.com/npsbeograd/NPS-public/_wiki/wikis/NPS%20Home/366/Package-import

# How to import Travel Expenses package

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

