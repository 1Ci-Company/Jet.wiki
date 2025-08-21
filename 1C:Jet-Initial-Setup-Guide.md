# 1C:Jet Initial Setup Guide

Welcome to **1C:Jet** – a simple and flexible accounting app designed for small businesses. Whether you're just starting or switching from spreadsheets, this guide will walk you through the first steps to get your system up and running.

You can download the latest version of the app here:
- 👉 [Download from 1C:Jet](https://jet.1ci.com/#download)
- 👉 [GitHub Repository](https://github.com/1Ci-Company/Jet)

## 1. Choose How You Want to Work

When setting up **1C:Jet**, the first step is to decide how you want to store your data:

- **File-based mode**: Best for single users or testing. All your data is saved in one local file.
- **Server-based mode**: Recommended for multiple users or better performance and security.

💡 **Note**: If you choose the server-based option, you may need to install additional components, such as:
- A database server (e.g., PostgreSQL or MS SQL Server)
- 1C platform components that support server operation

Make sure your system meets the technical requirements. You can find detailed setup instructions in the [1C:Enterprise Administrator Guide](https://1ci.com).

<img width="453" height="467" alt="image10" src="https://github.com/user-attachments/assets/30ba00db-b288-4775-ada0-716dfdbbfed6" />
<img width="453" height="466" alt="image22" src="https://github.com/user-attachments/assets/fa4a255c-d667-496c-9785-b77d6d37efb4" />
<img width="454" height="469" alt="image34" src="https://github.com/user-attachments/assets/145d97b9-86b4-4ce5-afe0-a9a2738b6114" />
<img width="453" height="467" alt="image19" src="https://github.com/user-attachments/assets/76180a10-fe33-4e8e-879b-1f88437e140a" />
<img width="454" height="469" alt="image8" src="https://github.com/user-attachments/assets/e943f4d5-5491-4668-84ef-df5a17dfa668" />

## 2. Add an Admin User

Before doing anything else, open your **1C:Jet** base in **Enterprise Mode** (not Designer Mode). This is where you'll use the system and set it up for daily work.

✅ **Enterprise Mode** is the regular working mode for users. **Designer Mode** is for developers or technical adjustments.

<img width="1444" height="773" alt="image45" src="https://github.com/user-attachments/assets/b3952d68-c5da-41e1-a3f3-04fb64ec5860" />

Then, add a user with **Administrator rights**. This user will have full access to all settings and features and can help set up everything for your business.

<img width="1445" height="771" alt="image27" src="https://github.com/user-attachments/assets/5c7d8b13-f095-4b0e-9694-0c400ca862f3" />
<img width="1446" height="773" alt="image5" src="https://github.com/user-attachments/assets/8bf61480-becd-46bc-9893-514c4627dcfe" />
<img width="1444" height="771" alt="image21" src="https://github.com/user-attachments/assets/27e67a5a-f764-4f5d-a672-d54c6ceaa890" />
<img width="1445" height="773" alt="image6" src="https://github.com/user-attachments/assets/5b1313b6-aafc-4e03-a6ac-bca17491a5d6" />

After creating the admin user, reopen the base and log in as that user to ensure full access to all features and settings.


## 3. Turn On Useful Features

**1C:Jet** comes with many helpful tools. You can enable or disable them based on your business needs, including:
- Properties and labels

<img width="1440" height="769" alt="image18" src="https://github.com/user-attachments/assets/6e76465c-addc-4f0c-aa9d-3a1295115fbc" />
<img width="1440" height="767" alt="image42" src="https://github.com/user-attachments/assets/c0674f47-f332-47c0-8675-e410f8ddec59" />

- Business processes and tasks
- Notes and reminders
- Email integration
- Message templates
<img width="1441" height="772" alt="image16" src="https://github.com/user-attachments/assets/829a1365-b1c5-4232-9dfc-8ed21693560f" />
<img width="1443" height="770" alt="image23" src="https://github.com/user-attachments/assets/f6c29b96-053b-4d9c-9bdd-054acfda41ee" />

- Additional reports and data processors

<img width="1440" height="769" alt="image2" src="https://github.com/user-attachments/assets/30f2c484-41dc-4d47-8144-1284a7767b06" />
<img width="1440" height="767" alt="image11" src="https://github.com/user-attachments/assets/0cbf9f35-3373-486e-a942-2e0a65babbed" />

## 4. Enter Your Company Details

Fill in your company’s information, such as:
- Legal name and alias
- Tax number (TIN)
- Contact info

This ensures everything looks correct on invoices, reports, and printed documents.

In this step, choose your **presentation currency** — the currency in which your reports and financial data will be shown. All operations in other currencies will be automatically recalculated into this currency. If the currency you need isn’t listed, you can add it easily.

<img width="1441" height="766" alt="image33" src="https://github.com/user-attachments/assets/96b5584f-b485-4038-8053-019cc2e31a16" />
<img width="903" height="380" alt="image4" src="https://github.com/user-attachments/assets/541347c5-0489-4909-8922-bfae8c9db336" />
<img width="1443" height="772" alt="image13" src="https://github.com/user-attachments/assets/d5a5b9e1-20ac-4c19-99fc-9e369c3d57ff" />
<img width="897" height="374" alt="image46" src="https://github.com/user-attachments/assets/a18d6a42-eec2-4800-9bf2-e43cfc17094b" />



✅ **That’s it for the initial settings!**  
Now that your company information and settings are in place, you're ready to move on to filling in data for entering documents — such as products, customers, and prices.

![Company Details](image4.png)

## 5. Add Your Products and Services

📌 Before adding products, fill in the related catalogs that products depend on to ensure smooth operation. These include:
- **Units of Measure (UOM)** — e.g., piece, box, hour
- **VAT rates** — if your business uses taxes
- **Product groups** — to organize items (e.g., Books, Services, Stationery)

🧩 Decide which **product attributes** you need to track in the database. Consider:
- What filters do you want in sales reports? (e.g., by size, author, color)
- Which fields help select products when creating purchase or sales documents?
- Do you need to track product variants or details like size or brand?

If you need to store additional details, use the **“Additional attributes”** tool to add custom fields tailored to your business.

<img width="1440" height="769" alt="image18" src="https://github.com/user-attachments/assets/4882c541-9845-46d5-9b38-cf1ed8b9f276" />
<img width="1441" height="768" alt="image43" src="https://github.com/user-attachments/assets/88d50a4e-1d5e-487b-8395-5287726a46e9" />
<img width="1444" height="769" alt="image39" src="https://github.com/user-attachments/assets/58a80417-910a-482e-aaaf-798bd540d4e6" />
<img width="1455" height="791" alt="image31" src="https://github.com/user-attachments/assets/3975d443-c0ab-4e1b-81e3-870180f073f1" />
<img width="1443" height="767" alt="image35" src="https://github.com/user-attachments/assets/5534008e-662a-4e28-801e-df99bdf74858" />


🛠️ This recommendation also applies to other catalogs (like Customers or Warehouses) and documents. Adding custom fields helps adapt **1C:Jet** to your workflow and reporting needs without development.

Once you're clear on your needs, add your products and services:
- Enter them manually
- Import from a file using the built-in import tool

⚠️ **Note**: The import tool has limitations. Linked catalog items (like VAT rates, units of measure, or product groups) must already exist in the database before importing. For example, if a product uses the VAT rate "20%", this rate must be created in the system—otherwise, the import won’t assign it correctly.

Alternatively, if the standard import doesn’t meet your needs, you can create a custom data loading processor using simple programming in 1C.

<img width="1441" height="768" alt="image37" src="https://github.com/user-attachments/assets/f0c4f20c-1b1f-422c-9251-abcadb1481c2" />
<img width="1442" height="768" alt="image38" src="https://github.com/user-attachments/assets/44991c4b-bf98-4935-9212-1c1f1333b317" />
<img width="1443" height="769" alt="image25" src="https://github.com/user-attachments/assets/f8c5e7a8-cf6f-45ff-ad79-52c61cb43988" />
<img width="1536" height="803" alt="image12" src="https://github.com/user-attachments/assets/0ad0f7af-5697-4f09-94c1-f8b07fb8e0cb" />
<img width="1441" height="767" alt="image41" src="https://github.com/user-attachments/assets/92d1c7b4-fde2-45eb-9904-f2af45a23dae" />

## 6. Set Prices

If you use price lists, now is the time to enter them. This helps when creating sales documents later.

First, create the necessary **price types**, such as:
- Retail Price
- Wholesale Price
- Special Offer

Setting up multiple price types allows you to handle different pricing strategies for various customer groups.

Then, assign prices to products:
- Set prices manually in the prices setup
- Import from a file using the built-in import tool

💡 **Tip**: You can create new price lists based on existing ones by increasing or decreasing prices by a percentage or fixed amount, making it easy to adjust for discounts, seasonal changes, or inflation.

![Price Setup](image6.png)

## 7. Add Your Customers and Suppliers

In **1C:Jet**, both customers and suppliers are managed in a single catalog called **Counterparties**.

Before starting, consider:
1. Do you need **additional attributes** (e.g., contact person, region, payment terms, or customer category)? Use the **“Additional attributes”** tool to add custom fields for better reporting or filtering.
2. Choose how to add counterparties:
   - Enter them manually, one by one
   - Load them from a file using the import tool

🔄 When importing, load data directly into the **Counterparties** catalog, which holds both customers and suppliers. You can later mark each entry as a **Customer**, **Supplier**, or both, depending on your workflow.

If your business is simple, you can start with a single “Customer” or “Supplier” record and expand as needed.

![Counterparties](image7.png)

## 8. Set Up Warehouses

If your business tracks inventory, set up your **warehouse(s)** to check product availability during sales, purchases, and inventory operations.

Before starting:
1. If your warehouses have specific details (e.g., location, responsible person, or storage type), use the **“Additional attributes”** tool to add custom fields for better filtering or reporting.
2. Add warehouses by:
   - Entering them manually, one by one
   - Loading them from a file using the import tool

If you don’t have distinct storage areas, create one common warehouse to track inventory accurately without complexity.

![Warehouse Setup](image8.png)

## 9. Add Currencies and Bank Accounts

- Add any **currencies** your business uses (e.g., IDR, USD).

💱 **Note**:
- **1C:Jet** does not include automatic exchange rate loading. For current rates from an external source, create a custom integration using 1C language.
- For currencies other than your **base (presentation) currency** (set in Point 4), manually input exchange rates to recalculate amounts accurately. By default, the system sets the rate to 1, which may lead to inaccurate reports if not corrected.

- Set up your **cash and bank accounts** to record payments and receipts. You’ll get detailed turnover and balances for each account, broken down by:
  - Operation type
  - Document reference (and all data inside it)
  - Date and amount
  - Currency

This provides complete visibility into your company’s cash flow and helps with reconciliation and auditing.

![Currencies and Accounts](image9.png)

## 10. Choose a Start Date

Decide the date when you'll officially start using **1C:Jet** for your accounting.

🔔 **This is a very important step**:
- All **opening balances** (inventory, cash, bank, payables, receivables, etc.) as of this date must be entered using the appropriate opening balance documents (see next step).
- From this date forward, all business documents (sales, purchases, payments, etc.) must be entered into **1C:Jet** to ensure complete and accurate records.

Failing to enter all documents from the chosen date will result in incomplete reports and inaccurate balances.

![Start Date](image10.png)

## 11. Enter Opening Balances

Before starting daily work, add the current balances as of your chosen start date:

- **Inventory**: Use an **Inventory Increase** document (one for each warehouse).
  📥 You can import inventory data from a file using the built-in import tool — helpful for large numbers of items or warehouses. Ensure related catalogs (products, warehouses, UOMs) are created beforehand.

  The **Price** field in the **Inventory Increase** document represents the product’s cost, which will:
  - Be used to calculate profit when the item is sold
  - Appear in the **Stock Statement** report and affect inventory valuation.

- **Cash and bank**: Enter balances for each account.
  - Use a **Bank Receipt** document with the operation type set to **Other** for bank account balances.
  - Use a **Cash Receipt** document with the operation type **Other** for cash-on-hand balances.

  These document types allow you to record balances as incoming funds without linking to a specific customer or sale.

- **Receivables and payables**:
  **1C:Jet** does not have a dedicated opening balance document for AR/AP. Instead:
  - Use a **Sales Invoice** to register receivables.
  - Use a **Supplier Invoice** to register payables.
  - Create a placeholder product (with service type, e.g., "Opening balances input") for these documents.
  - Set the document date **before the Start Date** to avoid affecting actual sales or purchase reports.

- **Customer/supplier advances**:
  To register advances from customers or prepayments to suppliers, use:
  - **Bank Receipt** or **Cash Receipt** — for advances from customers.
  - **Bank Payment** or **Cash Payment** — for advances to suppliers.

  📝 Leave the **Document** field empty to indicate it’s an advance, not a payment linked to an existing invoice.

Use built-in reports like **Supplier Balance** and **Customer Balance** to verify payables and receivables.

![Opening Balances](image11.png)

## 12. Add Users to the Infobase

Now that your base is configured and opening balances are in place, add users who will work in the system.

👥 To add users:
- Open the infobase in **Enterprise Mode**.
- Go to **Administration → Users**.
- Create a new user for each person who needs access.

![User Setup](image12.png)

## 13. Learn the Key Processes

Once your setup is complete, explore the main features of **1C:Jet**:
- Buying goods or services
- Making sales
- Receiving and sending payments
- Transferring goods between warehouses
- Viewing reports
- Calculating costs

![Key Processes](image13.png)

## 14. Customize as You Go

**1C:Jet** is flexible. You can:
- Add your own print templates for invoices
- Choose which reports to use regularly
- Set up reminders for objects
- Learn advanced features like deleting test data or customizing lists

![Customization](image14.png)

## That’s It!

You're now ready to start using **1C:Jet** to manage your business. The setup takes just a short time, and once it’s done, you’ll have a clear view of your sales, purchases, inventory, and cash flow — all in one place.

If you get stuck or want to learn more, check out our [GitHub page](https://github.com/1Ci-Company/Jet) or ask the community for help.

![Final Setup](image15.png)Initial setup guide
Welcome to 1C:Jet – a simple and flexible accounting app designed for small businesses. Whether you're just starting or switching from spreadsheets, this guide will walk you through the first steps to get your system up and running.
You can download the latest version of the app here:
 👉 https://jet.1ci.com/#download 
 👉 https://github.com/1Ci-Company/Jet
________________________________________
1. Choose how you want to work
When setting up 1C Jet, the first step is to decide how you want to store your data:
●	File-based mode: Best for single users or testing. All your data is saved in one local file.

●	Server-based mode: Recommended if you have multiple users or want better performance and security.

💡 Note: If you choose the server-based option, you may need to install some additional components, such as:
●	A database server (e.g., PostgreSQL or MS SQL Server)

●	1C platform components that support server operation

Make sure your system is ready for the setup you choose. You can find technical requirements and setup instructions on the [1C:Enterprise. Administrator Guide](https://kb.1ci.com/1C_Enterprise_Platform/Guides/Administrator_Guides/1C_Enterprise_8.3.24_Administrator_Guide._Client_Server_Mode/).
 
 
 
 
 
________________________________________
2. Add an Admin user
Before doing anything else, open your 1C:Jet base in Enterprise Mode (not Designer Mode). This is where you'll actually use the system and set it up for daily work.
✅ Enterprise Mode is the regular working mode for users. Designer Mode is for developers or technical adjustments.
 
Then, add a user with Administrator rights. This user will have full access to all settings and features and can help set up everything for your business.
 
 
 
 

After creating the admin user, reopen the base and log in as that user. This ensures you have full access to all features and settings as you continue the setup.

________________________________________
3. Turn on useful features
1C:Jet comes with many helpful tools. You can enable or disable them based on what your business needs. These include:
●	Properties and labels
 
 
●	Business processes and tasks

●	Notes and reminders

●	Email integration

●	Message templates

●	Business processes and tasks
 
 
●	Additional reports and data processors
 
 

________________________________________
4. Enter your company details
Fill in your company’s information like:
●	Legal name and alias

●	Tax number (TIN)

●	Contact info
This helps ensure everything looks right on invoices, reports, print documents.
In this step, you also need to choose your presentation currency — this is the currency in which your reports and financial data will be shown.
All operations in other currencies will be automatically recalculated into this presentation currency. If the currency you need isn't listed in the system, you can easily add it.
 
 
 
 
________________________________________

✅ That’s it for the initial settings!
Now that your company information and settings are in place, you're ready to move on to the next step: filling in the data you'll need to start entering documents — such as products, customers, and prices.

________________________________________
5. Add your products and services
📌 Before adding products, it's important to fill in the related catalogs that products depend on. This ensures everything works smoothly when you start entering sales and purchases. These catalogs include:
●	Units of Measure (UOM) — for example: piece, box, hour.

●	VAT rates — if your business uses taxes

●	Product groups — to help organize items (e.g., Books, Services, Stationery)

🧩 Also, decide which product attributes you need to keep in the database.
 Think about how you plan to use and analyze your product data. This will help you understand which fields are important:
●	What filters do you want in your sales reports? (e.g., by size, author, color)

●	Which fields should help you select products when creating purchase or sales documents?

●	Do you need to track product variants or extra details like size or brand?
If you need to store additional details that aren’t already available by default, you can add custom fields using the “Additional attributes” tool. This allows you to tailor the system to your business's specific needs.
 
 
 
 
 

🛠️ This recommendation also applies to other catalogs (like Customers or Warehouses) and even to documents. Adding custom fields helps you adapt Jet to your specific workflow and reporting needs without development.

Once you're clear on what you need, you can begin adding your products and services:
●	Enter them manually

●	Import from a file using the built-in import tool
⚠️ Note: The import tool has some limitations. Any linked catalog items (like VAT rates, units of measure, or product groups) must already exist in the database before you import.
For example, if a product uses the VAT rate "20%", this VAT rate must already be created in the system—otherwise, the import won’t assign it correctly.

●	Or, if the standard import doesn’t meet your needs, you can create your own custom data loading data  processor using simple programming in 1C
 
 
 
 
 

________________________________________
6. Set prices
If you use price lists, now is the time to enter them. This helps when you create sales documents later.
Before you can assign prices to products, you first need to create the necessary price types — for example:
●	Retail Price

●	Wholesale Price

●	Special Offer

Setting up multiple price types allows you to handle different pricing strategies for different customer groups.
Once the price types are in place, you can assign prices to products:
●	Set prices manually in the prices setup

●	Or use the Import from file using the built-in import tool

 
 
 
 
💡 Tip: In the future, you can easily create new price lists based on existing ones — for example, by increasing or decreasing current prices by a percentage or a fixed amount. This makes it quick to adjust pricing for discounts, seasonal changes, or inflation.
________________________________________
7. Add your customers and suppliers
In 1C:Jet, both customers and suppliers are managed in a single catalog called Counterparties.
Before you start, keep in mind two important steps:
1.	Decide if you need additional attributes — such as contact person, region, payment terms, or customer category.
 If needed, you can easily add custom fields using the “Additional attributes” tool to match your business needs and improve reporting or filtering later on.

2.	Choose how you’ll add your counterparties — either:

○	Enter them manually, one by one

○	Or load them from a file using the import tool

🔄 When importing, be sure to load data directly into the Counterparties catalog, since it holds both customers and suppliers.
 You can later mark each entry as a Customer, Supplier, or both, depending on how you work with them.
If your business is very simple, you can start with just a single “Customer” or “Supplier” record and expand as needed.
 
________________________________________
8. Set up warehouses
If your business tracks inventory, set up your warehouse(s) here. The system will use them to check product availability during sales, purchases, and inventory operations.
Before you start, keep in mind two important steps:
1.	If your warehouses have specific details you want to track — like location, responsible person, or storage type — you can add custom fields using the “Additional attributes” tool. This allows you to tailor the catalog to your business needs and improve filtering or reporting.
2.	How to add warehouses:

○	Enter them manually, one by one

○	Or load them from a file using the import tool

If you don’t have distinct storage areas, simply create one common warehouse to use for all stock movements. This will still allow you to track inventory accurately without adding unnecessary complexity.
________________________________________
9. Add currencies and bank accounts
●	Add any currencies your business uses (e.g., IDR, USD)
💱 Note:
●	1C:Jet does not include automatic exchange rate loading. If you need current rates from an external source, you'll need to create a custom integration using 1C language.
●	For any currency other than your base (presentation) currency — defined in your company details (see Point 4) — you must manually input exchange rates so the system can recalculate amounts into the base currency.
→ By default, the system sets the rate to 1, which may lead to inaccurate reports if not corrected.

  

●	Set up your cash and bank accounts so you can record payments and receipts
You’ll be able to view detailed turnover and balances for each account, with full breakdowns by:
○	Operation type

○	Document reference (and all data inside it)

○	Date and amount

○	Currency

This gives you complete visibility into your company’s cash flow and helps with reconciliation and auditing.
 
 

________________________________________
10. Choose a start date
Decide the date when you'll officially start using 1C:Jet for your accounting.
🔔 This is a very important step.
●	All opening balances (inventory, cash, bank, payables, receivables, etc.) as of this date must be entered using the appropriate opening balance documents (see next step).

●	From this date forward, all business documents (sales, purchases, payments, etc.) must be entered into 1C:Jet.
 → This ensures your records are complete and accurate, and that your financial and stock data stays up to date.

Failing to enter all documents starting from the chosen date will result in incomplete reports and inaccurate balances.
________________________________________
11. Enter opening balances
Before you start daily work, add the current balances as of your chosen start date:
●	Inventory: Use an Inventory increase document (one for each warehouse)
📥 You can import inventory data from a file using the built-in import tool — a helpful option if you have a large number of items or warehouses. Just make sure related catalogs (products, warehouses, UOMs) are created beforehand

The Price field in the Inventory Increase document represents the cost of the product. This cost will:
●	Be used to calculate profit when the item is sold

●	Appear in the Stock Statement report and affect inventory valuation
.
 
 

●	Cash and bank: enter how much money is in each account
Use a Bank Receipt document with the operation type set to Other to input your bank account balances
Use a Cash Receipt document with the operation type Other for your cash-on-hand balances
 
These document types allow you to record balances as incoming funds without linking them to a specific customer or sale.

 
 

●	Receivables and payables
1C:Jet does not have a dedicated opening balance document for AR/AP. Instead:
○	Use a Sales Invoice to register receivables

○	Use a Supplier Invoice to register payables

○	Create a placeholder product (with service type) (e.g., "Opening balances input") and use it in these documents

○	Set the document date before the Start Date to avoid affecting your actual sales or purchase reports
 
 
●	Customer/supplier advances
To register advances from customers or prepayments to suppliers, use:
●	Bank Receipt or Cash Receipt — for advances from customers

●	Bank Payment or Cash Payment — for advances to suppliers

📝 Leave the Document field empty — this tells the system it's an advance, not a payment linked to an existing invoice.
 
Use built-in reports to double-check that everything is correct, including the Supplier Balance and Customer Balance reports to verify payables and receivables.
________________________________________
12. Add users to the infobase
Now that your base is configured and opening balances are in place, it’s time to add users who will work in the system.
👥 To add users:
●	Open the infobase in Enterprise Mode

●	Go to Administration → Users

●	Create a new user for each person who needs access
________________________________________
13. Learn the key processes
Once your setup is complete, you’re ready to explore the main features of 1C:Jet:
●	Buying goods or services

●	Making sales

●	Receiving and sending payments

●	Transferring goods between warehouses

●	Viewing reports

●	Calculating costs

________________________________________
14. Customize as you go
1C:Jet is flexible. You can:
●	Add your own print templates for invoices

●	Choose which reports to use regularly

●	Set up reminders for objects

●	Learn about advanced features like deleting test data or customising lists

________________________________________
That’s it!
You're now ready to start using 1C:Jet to manage your business. The setup takes just a short time, and once it’s done, you’ll have a clear view of your sales, purchases, inventory, and cash flow — all in one place.
If you get stuck or want to learn more, check out our GitHub page or ask the community for help.