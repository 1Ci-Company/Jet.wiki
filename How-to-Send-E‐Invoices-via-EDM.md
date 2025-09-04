# 1. Introduction
This document provides guidance on how to use **1C:Jet** together with **EDM**, an official electronic document integrator in Turkey, for sending **E-Invoices (E-Fatura)** and **E-Archive Invoices (E-Arşiv Fatura)**.
The tutorial is designed for users who are new to electronic invoicing and explains the basic concepts, requirements, and procedures for setting up and using the integration.
---  
## What is E-Invoice (E-Fatura)?
An **E-Invoice** is the electronic equivalent of a paper invoice. In Turkey, it is a legally recognized document used for business-to-business (B2B) transactions.
Key points:
- E-Invoices are exchanged through the **Revenue Administration (GİB)** system.
- Both the sender and the recipient must be registered in the E-Invoice system.
- They hold the same legal status as paper invoices but provide efficiency, security, and cost advantages.
---  
## What is E-Archive (E-Arşiv Fatura)?
An **E-Archive Invoice** is also a type of electronic invoice, but it differs from an **E-Invoice** in the following key ways:
- E-invoices are for businesses registered in the e-invoice system, while e-archive invoices are for those who are **not registered**, such as small companies or end consumers.
- E-invoices are sent directly to the recipient via the Revenue Administration's (GİB) gateway. For e-archive, a daily report is sent to the GİB, typically managed by the integrator.
- E-invoices are purely digital and cannot be replaced with paper. E-archive invoices are electronic but can also be delivered to the customer in paper format and must contain a **time stamp**.
---  
## What is EDM?
**EDM** is an authorized **integrator company** in Turkey. It acts as an intermediary between your accounting system (**1C:Jet**) and the government platform (**GİB**).
- Invoices are created in **1C:Jet** and transmitted to EDM.
- EDM forwards the invoices to **GİB** and subsequently to the customer.
- This process eliminates the need to log in to multiple platforms and centralizes the workflow.
---  
## How does 1C:Jet support EDM integration?
1C:Jet provides built-in integration with EDM, allowing users to:
- Prepare invoices directly within the system.
- Send them to EDM with a single action.
- Monitor the transmission and status of each invoice.

This integration reduces manual effort and ensures compliance with legal requirements.

```
╭────────╮      ╭───────╮      ╭───────╮
│ 1C:Jet │ <══> │  EDM  │ <══> │  GİB  │
╰────────╯      ╰───────╯      ╰───────╯
```

---  
## Scope of this guide
This document explains how to:
1. Configure the EDM connection in **1C:Jet**.
2. Send an **E-Invoice** and **E-Archive**.
3. Verify the transmission status of documents.

# 2. Before you start
Before using **1C:Jet** with **EDM** for sending E-Invoices (E-Fatura) and E-Archive Invoices (E-Arşiv Fatura), certain prerequisites must be met. This chapter outlines the necessary requirements and preparations.
---  
## 2.1 Prerequisites
To begin, ensure that the following conditions are satisfied:
- **E-Invoice / E-Archive registration**
  - Your company must be registered with the Turkish Revenue Administration (**GİB**) for E-Invoice and/or E-Archive usage.
  - Registration can be completed via the GİB portal or through an authorized integrator.
- **EDM account**
  - An active account with **EDM**, the integrator, is required.
  - Login credentials (username and password) must be obtained from EDM.
- **XSLT template file**
  - An **XSLT file** defines the invoice layout (visual template) for sending invoices.
  - This file can be prepared and downloaded via the **EDM portal**.
  - It must be uploaded to 1C:Jet during setup to ensure invoices are formatted correctly.
---  
## 2.2 Information and documents required
Before configuring the system, have the following information available:
- Company **legal name** (as registered with GİB).   
- Company **legal address** (as registered with GİB).
- Tax Identification Number (**VKN**) or Turkish ID Number (**TCKN**) for individual taxpayers.
- Registered E-Invoice and/or E-Archive status.
- EDM account details (username and password).
- **Provider URL** (given by EDM for connection).
- **EDI e-mail address in URN format** (e.g., `urn:mail:test@edmbilisim.com.tr`).
- **XSLT template file** (prepared in the EDM portal).

# 3. First setup in 1C:Jet
This chapter describes the configuration process required to establish a connection between **1C:Jet** and **EDM**. Once completed, the system will be ready to send and track E-Invoices (E-Fatura) and E-Archive Invoices (E-Arşiv Fatura).
---  
## 3.1 Configuring Company Information

- **Company Info**  
  - Enter the official **Company Name** (as registered with GİB).  
  - Enter the **Tax Identification Number (VKN)** or **Turkish ID Number (TCKN)**.  
  - Enter the company’s **Legal Address** (as registered with GİB).  
  - Confirm the company’s registered **E-Invoice / E-Archive status**.  
  - Optionally, you may also fill in the following details:  
    - **Registration Number** – official trade registry number of the company.  
    - **Registration Country** – country where the company is legally registered.  
    - **Registration Date** – the date of official company registration.  
    - **MERSİS Number** – the company’s unique number in the Central Registration System (MERSİS).  
    - **Tax Office** – the name of the tax office where the company is registered.  

  Although these fields are optional, when filled they will be automatically included in the EDI documents transmitted to EDM and GİB.

  ![company_details_1](https://github.com/user-attachments/assets/e4e21f11-47c7-49a3-9ed6-0e291d63a5d3)
  ![company_details_2](https://github.com/user-attachments/assets/eff755d0-db74-4897-b0f4-0e78ef74344f)
  ![company_details_3](https://github.com/user-attachments/assets/814e0131-4a85-4791-90be-7ef6f91329bc)
  
- **Tax Settings**
  - If the company is subject to **VAT Withholding (KDV Tevkifat)**, enable this option.

  Correct configuration in these windows ensures that invoices are generated with legally compliant company and tax data. Missing or incorrect settings may cause invoices to be rejected by GİB. 
  ![tax_settings_1](https://github.com/user-attachments/assets/6d7ef9ae-bc5e-4bc7-9860-23f017f65454)
  ![tax_settings_2](https://github.com/user-attachments/assets/1476a321-cf5f-43b4-9cda-6b29ce90698f)
---  
## 3.2 Uploading the XSLT templates
To ensure that invoices are generated in the correct format:
1. Log in to the **EDM Portal**.
2. Prepare and download the required **XSLT files** via the provided tool.
3. In **1C:Jet**, open the **EDI** section and navigate to **XSLT templates**.
4. Upload the XSLT file into the system.
5. Confirm that the template has been saved successfully.

This template will be required later during EDI profile configuration.

![xslt_1](https://github.com/user-attachments/assets/9c57ba8d-fdc2-4a3b-bec7-53f653a00ff3)
![xslt_2](https://github.com/user-attachments/assets/2f4097e8-8ee6-4783-ad52-a88d8b175d46)
![xslt_3](https://github.com/user-attachments/assets/1b610461-3500-4276-b230-5327ef5f4cdf)
![xslt_4](https://github.com/user-attachments/assets/c3a8a034-650e-4e21-a7d3-04b14126c8af)

> **Tip:** If you need to edit or customize the XSLT template, you may use the open-source tool available on GitHub: [XSLT Template Editor](https://github.com/sefasenlik/xslt-template-editor).
---  
## 3.3 Creating and configuring an EDI profile
To establish communication with EDM, it is necessary to create an **EDI profile** in 1C:Jet. This profile contains both company-level preferences and provider connection parameters.

Follow the steps below:
1. Open the **EDI** section and navigate to **EDI profiles**.   
2. Create a **new EDI Profile**. A profile editing window will open.

![edi_1](https://github.com/user-attachments/assets/186f3aa2-bf22-40f8-94af-9d1473d55479)
![edi_2](https://github.com/user-attachments/assets/8cb4417b-3408-47aa-9169-71b8bb3eb83e)

### Main tab configuration
3. Enter a **Description** for the profile. This can be filled in any convenient way for internal identification.
4. If the company will also send **E-Invoices** (not only E-Archive), enable the checkbox **Use E-Invoice**.
5. Enter the **Sender tag E-Invoice** in **URN format** (e.g., `urn:mail:test@edmbilisim.com.tr`).
6. If **Use E-Invoice** is enabled:
    - Specify the **E-Invoice start date**.
    - Select the **E-Invoice scenario**:
      - **Basic Invoice**
      - **Commercial Invoice**

    ![edi_3](https://github.com/user-attachments/assets/3a6b8e22-e9ae-46f7-8f28-8318499514af)

### Settings tab Configuration
7. Go to the **Settings** tab.
![edi_4](https://github.com/user-attachments/assets/aceb8f13-db39-4b7d-aa08-0d95fa1c8ec2)

#### Provider group
8. In the **Provider** group, modify the existing row or create a **new provider**.
9. In the provider editing window, fill in the following:
    - **Provider** – select *EDM*.
    - **Description** – fill in any suitable description.
    - **Credentials** – enter the **Username**, **Password**, and **Provider URL** provided by EDM.
10. Click **Add and Close** to save the provider details.
![edi_5](https://github.com/user-attachments/assets/ef8412dc-1580-4c11-986d-4e07338893da)  
#### Documents group
11. In the **Documents** group, add a new line for each document type that will be transmitted (E-Archive only, or both E-Invoice and E-Archive).
12. In the **Document** column, select **Sales Invoice**.
13. In the **XSLT** column, select the template prepared in the previous step (Section 3.2).

After completing these steps, the EDI Profile will be ready for use.

![edi_6](https://github.com/user-attachments/assets/170137a9-89a2-415f-b0cb-79698d79a389)
---  
## 3.4 Testing the Connection
After completing the configuration:
1. Click **Save** in the settings window.  
2. Click **Test connection** in the settings window.
3. Verify that a confirmation message is displayed.
4. If the connection fails, recheck all entered details (username, password, provider URL, URN e-mail, XSLT file). 

> **Warning:** Only after a successful test should the system be used for invoice transmission.

![edi_7](https://github.com/user-attachments/assets/3b281748-1614-4146-95a1-b5e016d94436) 
---  
## 3.5 Common Setup Mistakes
During initial configuration, the following errors are frequently encountered: 

- **Legal name is empty**
  - 1C:Jet uses both **Alias** and **Legal name** to identify individuals or businesses. **Alias** is for internal use within the application.
  - Ensure the **Legal name** field is filled for both the company and the customer to facilitate the exchange of electronic documents.
- **Incorrect URN format**
  - Example of valid format: `urn:mail:[test@edmbilisim.com](test@edmbilisim.com).tr`.
  - Ensure that the prefix `urn:mail:` is included.
- **Wrong Provider URL**
  - Using an incorrect or outdated URL will prevent communication with EDM.
  - Always confirm the correct URL with EDM support.
- **Typing errors in username or password**
  - Verify credentials exactly as provided by EDM.
  - Pay attention to uppercase/lowercase/space characters.

By checking these points, most setup-related issues can be avoided.

## 3.6 Extra Settings  

In addition to the standard profile configuration, certain optional settings can be applied to enhance the information included in electronic documents.  

### 1. Adding Bank Information to the E-Document Footer  

It is possible to automatically include bank account information in the footer of an electronic invoice.  

1. Open the **Bank** tab in the EDI Profile.  
2. Specify the following parameters:  
   - **E-Documment Scenario** – select the scenario in which the bank information should be applied.  
   - **Counterparty** – define the customer for whom the bank information will be valid.  
   - **Bank** – select the bank account to be included.  
3. When an invoice is issued with the selected scenario and counterparty, the specified bank information will be automatically inserted into the electronic document.

![edi_8](https://github.com/user-attachments/assets/8e3971e7-560f-4383-a341-41d4069b4112)

### 2. Setting Custom Prefixes for Documents  

1C:Jet allows defining **custom prefixes** for invoices generated and sent via EDM.  

1. In the **Document prefixes** of the EDI Profile, choose whether to:  
   - Set **one common prefix** for all invoices, or  
   - Assign **different prefixes** depending on the document type or the warehouse from which the products are sold.  

Custom prefixes can be useful for:   
- Distinguishing invoices sent from 1C:Jet inside the **EDM portal**, making it easier to identify them among other documents.
- Distinguishing invoices issued from different branches or warehouses.   

![edi_9](https://github.com/user-attachments/assets/a2d3903c-f10a-4b2f-9e2d-9a5d2fda3b04)

# 4. Sending E-Documents (E-Invoice and E-Archive)  

After the setup described in Chapter 3 is complete, 1C:Jet is ready to issue and transmit electronic invoices through EDM. This chapter describes the process of creating, checking, sending, and verifying both E-Invoices and E-Archive Invoices.  

---

## 4.1 Creating a Customer and an Invoice  

Before a Sales Invoice can be created, the customer must first be registered in the system.  

1. Open the **Customers** catalog and create a **new customer**.  
2. Fill in the following details:  
   - **Legal Name** of the company or individual.  
   - **Tax Identification Number (VKN/TCKN)**.
   - **Tax office** of the company or individual.   
   - **Legal Address** of the company or individual.
   - **Email** of the company or individual.
3. Use the **E-Invoice Registration Check** button to verify whether the customer is registered in the GİB system for E-Invoice usage.  
   - If registered, the **E-Government** tab will be automatically filled with the official information retrieved from GİB.  
   - If not registered, the customer can still receive **E-Archive Invoices**.
4. On the **E-Government** tab, you may specify whether invoices for this customer should be sent as **Commercial** or **Basic**.  
   - If set to *Default*, the system will apply the value from the EDI Profile (see Section 3.3).  
   - If explicitly selected, this setting will override the profile configuration for this customer.  

  ![customer_1](https://github.com/user-attachments/assets/09673a2c-d93d-4c6b-bbae-0ac64818d295)
  ![customer_3](https://github.com/user-attachments/assets/8de6f8c7-f851-44fb-bdbd-d87c85a3757e)
  ![customer_2](https://github.com/user-attachments/assets/1ade8100-14e0-44ea-bb64-783bde7562fa) 

After the customer is created and verified:  

5. Open the **Sales Invoices** section.  
6. Create a **new Sales Invoice** document and select the customer.  
7. Enter the following mandatory details:  
   - **Invoice Date**.  
   - **Products or services** with quantity, unit price, and VAT rate.  
   - If the transaction is subject to **VAT Withholding (KDV Tevkifat)**, select the withholding option for each invoice line.  
   - Specify the **Tax Exemption Reason Code** for each invoice line with 0 VAT rate.  
8. Post the invoice.  

  ![invoice_1](https://github.com/user-attachments/assets/d98583c5-c407-4219-bbc5-2f0354aeba10)
  ![invoice_2](https://github.com/user-attachments/assets/104c507a-95bd-4e28-8eb6-9cae2b9ff620)
  ![invoice_3](https://github.com/user-attachments/assets/413f2cb5-5a1f-4e1e-98f3-c85e03731f65)
---

## 4.2 Creating and Checking the E-Document  

1. Open the saved Sales Invoice and select **EDI** - **Create e-document**.  
2. The system will generate the XML file of the invoice using the configured XSLT template.  
3. If no errors occur during generation, the invoice is considered correctly filled and ready for transmission.  
4. Select **EDI** - **Print** to preview the invoice. The system will display the completed XSLT template exactly as it will be delivered to the recipient.  
5. If an error is detected, you may **delete the created E-Document (EDI - Delete)**, correct the invoice data, and recreate it.

You can always view the current EDI state of the document on the **E-Invoice** tab.  
This tab contains the following information:  
- **Number** – the unique number of the generated E-Document.  
- **Type** – E-Invoice or E-Archive.  
- **Scenario** – type of document being exchanged in the EDI system. The possible values are:
   - TEMELFATURA – Basic invoice. Used for standard invoicing purposes.
   - TICARIFATURA – Commercial invoice. Typically used in trade or sales transactions.
   - IHRACAT – Export document. Used for goods being shipped out of the country.
   - TEMELIRSALIYE – Basic delivery note. Used to track shipped items and deliveries.
   - KAMU – Public sector document. Suitable for electronic documents issued to government institutions.
   - HKS – Marketplace registry system (Hal Kayıt Sistemi) invoice. It is required for traders and commission agents engaged in fruit and vegetable trade registered with HKS.
- **Identifier** – the unique EDI identifier (inbox) of the customer.  
- **Delivery Type** – method of transmission.  
- **Current Status** – real-time status of the document (e.g., Ready for exchange, Sent - Processing, Sent successfully, Rejected).  

![invoice_4](https://github.com/user-attachments/assets/e512a26f-6943-4e3e-9e01-187042d1f78c)
![invoice_5](https://github.com/user-attachments/assets/f256684d-611c-4839-a011-7673dd5695bf)
![invoice_6](https://github.com/user-attachments/assets/39b20bab-dc63-4801-aa20-249ba221b6a0)
![invoice_7](https://github.com/user-attachments/assets/ad26f44a-7094-4066-9c1f-18543f10fb67)
---

## 4.3 Sending via EDM  

1. Open the validated invoice.  
2. Select the option **EDI - Submit**.  
3. The system will transmit the prepared XML document to EDM.  

![invoice_8](https://github.com/user-attachments/assets/4108979a-e5ef-46a9-8425-ad7a37e67d56)

---

## 4.4 Checking Transmission Status  

1. After sending, the system will assign a **status** to the document:  
   - **Ready for exchange** – the invoice was successfully created.
   - **Sent - Processing** – the invoice was successfully transmitted to EDM.  
   - **Sent successfully** – the invoice has been forwarded to GİB (E-Invoice) or the customer (E-Archive).  
   - **Rejected** – the invoice was rejected (see Section 4.5).  
2. Statuses can be checked both inside the document card and EDM portal.  

---

## 4.5 Handling Rejections  

If an invoice is rejected, open the document and review the error message. Common reasons include:  

- Missing or incorrect buyer VKN/TCKN.  
- Incorrect tax rates or missing **VAT Withholding (KDV Tevkifat)** when required.  
- Choosing **VAT Exempt** without providing a valid **Tax Exemption Reason Code**.  
- Invalid XML structure due to an incorrect or missing XSLT template.  
- Attempting to send an E-Invoice without proper registration in the GİB system.  

After correcting the issue, you must **cancel the sending of the E-Document**, **delete the E-Document**, recreate it with the corrected data, and send it again through EDM.  

---

## 4.6 Verification in EDM  

1. Log in to the **EDM Portal**.  
2. Open the invoice list and confirm that the document appears with the correct number and date.  
3. Ensure the invoice is marked as **delivered to GİB** (for E-Invoices) or **delivered to the customer** (for E-Archive).  

![edm_2](https://github.com/user-attachments/assets/6cbf3286-bc1e-4b1d-87d0-750b71f2784d)
![edm_3](https://github.com/user-attachments/assets/51ede905-56e9-4cea-b78e-d86697e3f7eb)
---

## 4.7 Determining E-Invoice vs E-Archive  

1C:Jet automatically determines whether to send an invoice as E-Invoice or E-Archive based on the following conditions:  

| **Sender** is registered in the GİB E-Invoice system | **Receiver** is registered in the GİB E-Invoice system | Document type |
|------------------------------------------------------|--------------------------------------------------------|---------------|
| Yes                                                  | Yes                                                    | E-Invoice     |
| Yes                                                  | No                                                     | E-Archive     |
| No                                                   | Yes                                                    | E-Archive     |
| No                                                   | No                                                     | E-Archive     |

  This logic ensures that invoices are always sent in compliance with legal requirements and customer registration status. If there is conflicting data on the system or if the settings are not configured correctly, the user is provided with the relevant errors.

# 5. Tips & Best practices

Sending e-invoices and e-archives might seem tricky at first, but with a few smart habits, it can become a smooth part of your workflow. Here are some tips to help you use 1C:Jet + EDM confidently and safely.

---

## 1. Send commercial invoices first to a friendly company
- Before sending real invoices, try sending a test invoice to a **friendly company** who can safely reject it.  
- This lets you **see the process in action** without any risk, and helps you learn how EDM responses work.  

---

## 2. Keep track of sent documents
- Use the 1C:Jet history feature to see all sent invoices and e-archives.  
- 1C:Jet automatically maintains the **EDI – Taxpayer List**, which contains all official recipients of electronic invoices and their verified information.  

---

## 3. Avoid common mistakes

Here are the most frequent errors beginners make when sending e-invoices and e-archives—and how to avoid them:

1. **Legal address formatting**  
   - The legal address must be filled **line by line**, not in a single row.  
   - If you enter the whole address in one line, EDM will likely reject the document.
   - It is recommended to populate all address fields on 1C:Jet.

2. **Country code in legal address**  
   - Always use the **alpha-2 country code** (like `TR` for Turkey).  
   - Leaving it blank can cause errors.  

3. **Invoice unit codes**  
   - Units (like “kg” or “liter”) must have the correct **unit code** from the official list.  
   - Reference: [EDI XML Unit Codes](https://ticaret.gov.tr/gumruk-islemleri/dijital-gumruk-uygulamalari/edi-xml-referans-mesajlari/olcu-birimleri-kodlari)  
   - Using a non-standard unit code will make EDM reject the invoice.  

4. **VAT withholding code**  
   - If your invoice includes VAT withholding, make sure the code is filled correctly.  
   - Wrong codes will trigger a rejection.  

5. **Tax exemption reason**  
   - For tax-exempt invoices, the **exemption reason must be properly filled**.  
   - Leaving it blank or entering the wrong reason can invalidate the document.  

6. **Unique e-document number**  
   - Every e-invoice or e-archive must have a **unique number**.  
   - Duplicates are rejected by EDM, so check your numbering sequence carefully.

6. **Counterparty email is not filled**  
   - Leaving it blank will make EDM reject the invoice.  

---

## 4. Security and access tips
- Only give access to 1C:Jet + EDM credentials to trusted team members.  

---

## 5. When in doubt, ask for help
- Keep support contacts handy - EDM or [1C:Jet support](https://t.me/jet1ci) can clarify tricky cases.