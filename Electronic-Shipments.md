# 🔶 Overview

E-shipments in Business Central are electronic documents used to record and track the delivery of goods from the seller to the customer. They enable standardized and secure data exchange between the company and its customers through a digital format. The system integrates information about the goods, quantity, carrier, driver, and delivery address, allowing real-time transport tracking. E-shipments are created directly from the sales document and can be updated before sending, and the system also supports automatic status retrieval from the E-shipment Portal. This way, the delivery process becomes more efficient, transparent, and compliant with the applicable regulations of the Republic of Serbia.

# 🔶 Setting up E-shipments

By installing the E-shipment extension in a company, the basic and foundational—but crucial—settings required for its operation are automatically configured. These settings are already available in the system, and the user does not need to configure them manually. In the following documentation, we will go through these settings to familiarize users with what the installed extension includes and how the settings are organized, for a better understanding of its functionality.

## 🔹 E-document Services

On the E-document Services page, a service for E-shipment has been created. By clicking the New action, it is possible to create a new service. Within the service, the basic parameters are defined: Code, Description, Document Format, and Service Integration.

•	Code – A unique identifier for the service in the system.

•	Description – The name of the service that describes its purpose (E-shipment).

•	Document Format – Specifies the format and structure of the electronic document used when generating the E-shipment (NPS E-shipment).

•	Service Integration – Defines the method of exchanging the E-shipment with external systems or services (NPS E-shipment).


<img width="812" height="202" alt="image" src="https://github.com/user-attachments/assets/619b536f-171f-40e0-b56c-4c4c8d70ef47" />

<img width="639" height="540" alt="image" src="https://github.com/user-attachments/assets/673d2a67-58f3-442e-a35b-d62767947ef7" />

## 🔹 Workflow

In the context of E-shipments, the Workflow in Business Central is configured so that an E-shipment is created automatically but not sent automatically. This setup comes with the extension installation, so the user does not need to configure the workflow manually, and the documents will be ready for review or sending as needed by the user.


<img width="876" height="268" alt="image" src="https://github.com/user-attachments/assets/5258bb48-d795-4879-a502-e1aa006ffd8d" />


<img width="788" height="462" alt="image" src="https://github.com/user-attachments/assets/2a91d392-c0fb-40c7-b6fe-8eeaff116b73" />


On the E-document Services page, there is a service with the code ESHIPMENT, which will appear on the Workflow page in the E-document Service field.

<img width="788" height="435" alt="image" src="https://github.com/user-attachments/assets/7b46b78e-8f6a-43d5-98c1-baa8b223bbb4" />

# 🔶	Retrieving the API Key

After the extension has been installed, the next step is to configure E-shipments within Business Central. In the search field, enter E-shipment Setup to open the page where the necessary settings are applied. The API key must be retrieved from the E-shipment Portal, then copied and entered Business Central.

<img width="774" height="410" alt="image" src="https://github.com/user-attachments/assets/1711543c-4bde-42ed-971c-33fa7ab9adcf" />

<img width="850" height="243" alt="image" src="https://github.com/user-attachments/assets/1f1cd708-2cf8-4151-8de6-a56cfa46051d" />

On this page, E-shipments are configured in three steps. The first step is entering the API key, then by running the Set URLs to Default action, the appropriate URLs are configured, and finally, by checking the Enabled option, the E-shipment functionality is activated.

<img width="861" height="503" alt="image" src="https://github.com/user-attachments/assets/f2a9b66e-eabd-47e6-a2dc-45f77afbb1fd" />



