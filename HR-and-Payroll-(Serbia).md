# 🔶 Overview
 

| Help | Version | Release date|
|--|--|--|
| [**Human Resource Management**](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-human-resource-management) |  | |
| [Setting up the HRM Module](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-setting-up-the-hrm-module) |
| [Employee Card Structure](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-employee-card-structure) | | |
| [Record of Absence](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-record-of-absence) | | |
| [HR Reports](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-hr-reports) |  | |
| [**Payroll Module**](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-payroll-module) |  | |
| [Adjusting the Payroll Module](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-adjusting-the-payroll-module) |  | |
| [Suspensions](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-suspensions) |  | |
| [Calculation Management](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-calculation-management) |  | |
| [Entering Calculation Parameters](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-entering-calculation-parameters) |  | |
| [Carnet Lists](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-carnet-lists) |  | |
| [Starting Calculations](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-starting-calculations) |  | |
| [Calculation of the Advance Payment of Regular Work](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-calculation-of-the-advance-payment-of-regular-work) |  | |
| [Final Calculation of Regular Work](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-final-calculation-of-regular-work) |  | |
| [Reports and Analysis](https://github.com/NPSBeograd/NPS-Support/wiki/HR-and-Payroll-(Serbia)#-reports-and-analysis) |  | |



Released updates for Microsoft Business Central 365 Business Central

A released update is a cumulative set of files that includes all hotfixes and regulatory features that have been released for Microsoft Business Central.
The latest updates are listed in Release Notes in each article and include hotfixes and regulatory features for each package.

_You should always install the latest package._

Help us to improve our functionalities
If you have any improvements or want to report a new bug you have several channels that you can use to do that. Please follow simple instructions. In case of any additional questions or suggestions regarding the process. 

Please if you have any suggestion follow this [link](https://github.com/NPSBeograd/NPS-Support/issues/new?assignees=octocat&labels=suggestion&projects=Client+Support&template=FeatureSuggestion.yml&title=%5BSuggestion%5D%3A+).

If you want to report a bug please click [here](https://github.com/NPSBeograd/NPS-Support/issues/new?assignees=octocat&labels=bug&projects=Client+Support&template=BugReport.yml&title=%5BBug%5D%3A+).

The goal is to make the process simple and clear, so let us know how we can help you to achieve that.

# 🔶 Human Resource Management

When you log in to BC, simply click on the **HR Manager Profile** after accessing My Settings in the top right corner of the screen. From there, clicking on the three dots will open the role selection page.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/532c9775-6a38-43b9-89c0-1c684311f89e)

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/add24593-395b-401d-a2ae-416f78d570a2)


 **HR Role Center**

The Home Page of the Role Center consists of the Activities section which contains filtered groups of employees grouped on the basis of engagement (Employment based on Employment Contract and Engagement based on Outside Employment) and by status (In Preparation, Active, Inactive, Terminated).

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/8e96ab51-5006-47da-9223-198cc568e908)

Clicking on the **Employee List** in the menu opens a list of active employees.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/a3a318e6-01a8-4a00-8179-190a16195ccd)

On the List itself, you can change the appearance of the employee cards by clicking on the **List Arrangement** icon.

List arrangement options:
- List 
- Tall Tiles 
- Tiles 

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/2e9f84af-450e-481c-a893-574c54a48ad1)

The Employee List can be exported to Excel by clicking the **Open in Excel** icon.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/a4ddd754-69ff-4460-bd06-a3e548c8fd77)

# 🔶 Setting up the HRM Module

 **1. Setting up Human Resources**

The Human Resources module is initially set up by NPS and any subsequent change in the settings should be made with confirmation from the members of the NPS HRM team in order to maintain data integrity.

Clicking on the **Human Resources Setup** menu in the Actions section opens the HR Setup by tabs.

On the General tab:
- **Synchronize Resources**, if disabled, the modules can function independently. Every change of synchronization is recorded, on-off, you adjust the extension for the Word document and whether you want an automatic change of employee status.

- **Unique Employee ID** - if enabled, the system will not allow you to open multiple cards for an employee with the same JMBG.

- **Version Tracking Jobs** - if enabled, the history of the organizational chart and the history of jobs is tracked, and in connection with that, it is obligatory to enter the validity date in the code list of the Organization and the code list of Jobs.

On the **Calculation** tab, you set the calendar that is used, which is the calendar for salaries, the calculation of the price of labor (in the case when the contracted salary is defined by the coefficient) and whether it is calculated per hour or per month, and you enter the default number of working hours.

On the **Numbering** tab, we set numerical series for employees, for trainings and documents (Employment contract, Professional development contract, Holiday solutions and internal documents for employees).

On the **Safety at Work** tab you define the person responsible for Safety at Work.

 **2. Reductions**

In this section, you adjust the data for the reductions prescribed by law. For each reduction, we enter the years of duration or months of duration. You find this setting by typing **Reductions** in the **Search** option.

 **3. Work Types**

In the Work Types table, you set the types of work experience that you use to track to track work experience. You can find this setting typing **Work Types** in the **Search** option.

 **4. Pension setup**

In the **Pension Setup** table, you set the parameters for calculating the retirement date. You can find this setting by typing **Pension Setup** in the **Search** option.

 **5. Territories**

In this section you can find:

- **Postal/zip codes**
- **Municipalities**

# 🔶 Employee Card Structure

 **1. Employee profile**

Clicking on the **Employee List** menu opens the employee list.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/36a792d3-d164-4e66-9e58-92044c71523a)

Clicking on the **New** icon opens a tab for entering a New Employee.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/89c73c3a-8a10-4e56-bb14-8ded90fb40c3)

On the New **HR Employee Card**, fields marked with a red asterisk indicate that data entry for the same fields is **required**. If they are not filled in, activation of the employee is not possible.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/443fdb09-fd73-456b-a50c-02d61c959cb5)

The employee card is divided into the following tabs, ie certain segments with grouped related information:

- General
- Communication
- Employment
- Personal
- Organization
- Health Status
- Transportation
- Education
- Bank Accounts

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/1dcde5c7-c490-4f1e-8230-6ee1f680927a)

 **1.1. General tab**

On the Human Resources Setup page, the Employee Numbers are configured. This is the first field that will auto-populate on the General tab if Employee Numbers are configured.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/46e365fa-9a2a-49b4-a29d-c8ca6a871f2f)

The General tab contains the following basic information fields: First Name, Last Name, Address, Community Name, Post Code/City, City, Date of Birth, Employee ID, Gender, Employee Group,Foreigner,Invalid, External ID.

**1.2. Communication**

The Communication tab includes fields for entering an employee's contact details. This typically covers email addresses, phone numbers, and emergency contact information.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/bec966b7-edfb-4f29-b901-764f94f66b41)

**1.3. Employment**

The Employment tab encompasses details about the employee such as status, job title, and work hours. Some data is transferred from the employee's position, while other information is entered manually, and additional details are transferred from the Employee Past Labor page

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/25f83dc3-894c-4c46-bc92-a0315d3d8fa4)

**1.4. Personal**
 
The Persona tab pertains to additional employee details that are not included in the general tab, such as Religious Holidays, Celebration Dates, Citizenship, Passport Number, Driver's License Category, and so forth.
![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/b3ddc9b9-7484-400c-b8f9-81146c1fd689)


**1.5. Organization**

Data about the organization is transferred from position to position once all necessary data is entered at the position.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/65c7129c-04d2-4a35-86ee-4b85a0ae440f)

**1.6. Transportation**

The Transport tab defines the transportation options for the employee. This includes details about the employee's commuting arrangements and any company-provided transportation services.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/e942496e-3ad9-4ff2-ae7c-6e18bb36a594)

**1.7. Education**

Tab education enables tracking of employee education, as well as expiration of certificates and licenses.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/e9dd8ab7-861f-4276-a816-d676443ed40c)

**1.8. Bank Accounts**

Enter data about the employee's bank account.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/2daacb59-2722-4b9e-baad-dc00934f1309)

# 🔶 Record of Absence

# 🔶 HR-Reports

# 🔶 Payroll Module

# 🔶 Adjusting the Payroll Module

# 🔶 Suspensions

# 🔶 Calculation Management

# 🔶 Calculation of the Advance Payment of Regular Work

# 🔶 Carnet Lists

Carnet in Business Central is used for recording employee attendance and absence. It allows easy tracking of working hours, sick leave, annual leave, and other types of absences. The automation of data entry reduces the risk of errors.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/f18fe061-4b2b-44ea-938b-2beea8e4cdf1)

You will get a list of carnets and by clicking on New, a new carnet will open for further entry.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/edf2d26e-b8a3-40f0-939a-71ac713f2e03)

When the start and end dates are entered, it is necessary to run Read Work Hours.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/ad57238d-e3ed-42c1-b955-3e7393348351)

The next step is Transfer to Calculation, where the carnet is transferred for processing.

![image](https://github.com/NPSBeograd/NPS-Support/assets/141014255/b7def02b-d030-4c23-ad9d-1a73454d6714)

# 🔶 Entering Calculation Parameters

# 🔶 Final Calculation of Regular Work

# 🔶 Reports and Analysis

# 🔶 Starting Calculations











