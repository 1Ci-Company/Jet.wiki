# **Initial setup guide**

Welcome to **1C:Jet** – a simple and flexible accounting app designed for small businesses. Whether you're just starting or switching from spreadsheets, this guide will walk you through the first steps to get your system up and running.

You can download the latest version of the app here:  
 👉 [https://jet.1ci.com/\#download](https://jet.1ci.com/#download)   
 👉 [https://github.com/1Ci-Company/Jet](https://github.com/1Ci-Company/Jet)

---

## **1\. Choose how you want to work**

When setting up 1C:Jet, the first step is to decide how you want to store your data:

* **File-based mode**: Best for single users or testing. All your data is saved in one local file.

* **Server-based mode**: Recommended if you have multiple users or want better performance and security.

💡 **Note**: If you choose the server-based option, you may need to install some additional components, such as:

* A database server (e.g., PostgreSQL or MS SQL Server)

* 1C platform components that support server operation

Make sure your system is ready for the setup you choose. You can find technical requirements and setup instructions on the [1C:Enterprise. Administrator Guide](https://kb.1ci.com/1C_Enterprise_Platform/Guides/Administrator_Guides/1C_Enterprise_8.3.24_Administrator_Guide._Client_Server_Mode/).

![][image1]

![][image2]

![][image3]

![][image4]

![][image5]

---

## **2\. Add an Admin user**

Before doing anything else, open your 1C:Jet base in **Enterprise Mode** (not Designer Mode). This is where you'll actually use the system and set it up for daily work.

✅ Enterprise Mode is the regular working mode for users. Designer Mode is for developers or technical adjustments.

![][image6]

Then, add a user with **Administrator rights**. This user will have full access to all settings and features and can help set up everything for your business.

![][image7]  
![][image8]  
![][image9]  
![][image10]

After creating the admin user, **reopen the base and log in as that user**. This ensures you have full access to all features and settings as you continue the setup.

---

## **3\. Turn on useful features**

1C:Jet comes with many helpful tools. You can enable or disable them based on what your business needs. These include:

* Properties and labels

![][image11]

![][image12]

* Business processes and tasks

* Notes and reminders

* Email integration

* Message templates

* Business processes and tasks

![][image13]

![][image14]

* Additional reports and data processors

![][image15]

![][image16]

---

## **4\. Enter your company details**

Fill in your company’s information like:

* Legal name and alias

* Tax number (TIN)

* Contact info

This helps ensure everything looks right on invoices, reports, print documents.

In this step, you also need to choose your **presentation currency** — this is the currency in which your reports and financial data will be shown.

All operations in other currencies will be automatically recalculated into this presentation currency. If the currency you need isn't listed in the system, you can easily add it.

![][image17]

![][image18]

![][image19]

![][image20]

---

✅ **That’s it for the initial settings\!**  
Now that your company information and settings are in place, you're ready to move on to the next step: filling in the data you'll need to start entering documents — such as products, customers, and prices.

---

## **5\. Add your products and services**

📌 **Before adding products**, it's important to fill in the **related catalogs** that products depend on. This ensures everything works smoothly when you start entering sales and purchases. These catalogs include:

* Units of Measure (UOM) — for example: piece, box, hour.

* VAT rates — if your business uses taxes

* Product groups — to help organize items (e.g., Books, Services, Stationery)

🧩 Also, decide which **product attributes** you need to keep in the database.  
 Think about how you plan to use and analyze your product data. This will help you understand which fields are important:

* **What filters do you want in your sales reports?** (e.g., by size, author, color)

* **Which fields should help you select products when creating purchase or sales documents?**

* **Do you need to track product variants or extra details like size or brand?**

If you need to store additional details that aren’t already available by default, you can **add custom fields using the “Additional attributes” tool**. This allows you to tailor the system to your business's specific needs.

![][image21]

![][image22]

![][image23]

![][image24]

![][image25]

🛠️ This recommendation also applies to **other catalogs** (like Customers or Warehouses) and even to **documents**. Adding custom fields helps you adapt Jet to your specific workflow and reporting needs without development.

Once you're clear on what you need, you can begin adding your products and services:

* Enter them manually

* Import from a file using the built-in import tool  
  ⚠️ **Note:** The import tool has some limitations. Any **linked catalog items** (like VAT rates, units of measure, or product groups) must already exist in the database before you import.  
  For example, if a product uses the VAT rate "20%", this VAT rate must already be created in the system—otherwise, the import won’t assign it correctly.

* Or, if the standard import doesn’t meet your needs, you can create your own custom data loading data  processor using simple programming in 1C

![][image26]

![][image27]

![][image28]

![][image29]

![][image30]

---

## **6\. Set prices**

If you use price lists, now is the time to enter them. This helps when you create sales documents later.

Before you can assign prices to products, you first need to **create the necessary price types** — for example:

* **Retail Price**

* **Wholesale Price**

* **Special Offer**

Setting up multiple price types allows you to handle different pricing strategies for different customer groups.

Once the price types are in place, you can assign prices to products:

* Set prices manually in the prices setup

* Or use the **Import from file** using the built-in import tool

![][image31]

![][image32]

![][image33]

![][image34]

💡 **Tip:** In the future, you can easily create new price lists based on existing ones — for example, by increasing or decreasing current prices by a percentage or a fixed amount. This makes it quick to adjust pricing for discounts, seasonal changes, or inflation.

---

## **7\. Add your customers and suppliers**

In 1C:Jet, both **customers and suppliers** are managed in a single catalog called **Counterparties**.

Before you start, keep in mind two important steps:

1. **Decide if you need additional attributes** — such as contact person, region, payment terms, or customer category.  
    If needed, you can easily **add custom fields using the “Additional attributes” tool** to match your business needs and improve reporting or filtering later on.

2. **Choose how you’ll add your counterparties** — either:

   * Enter them **manually**, one by one

   * Or **load them from a file** using the import tool

🔄 When importing, be sure to load data directly into the **Counterparties** catalog, since it holds both customers and suppliers.  
 You can later mark each entry as a **Customer**, **Supplier**, or both, depending on how you work with them.

If your business is very simple, you can start with just a single “Customer” or “Supplier” record and expand as needed.

![][image35]  
---

## **8\. Set up warehouses**

If your business tracks inventory, set up your warehouse(s) here. The system will use them to check product availability during sales, purchases, and inventory operations.

Before you start, keep in mind two important steps:

1. If your warehouses have specific details you want to track — like location, responsible person, or storage type — you can add custom fields using the **“Additional attributes”** tool. This allows you to tailor the catalog to your business needs and improve filtering or reporting.  
2. How to add warehouses:

   * Enter them **manually**, one by one

   * Or **load them from a file** using the import tool

If you don’t have distinct storage areas, simply create one common warehouse to use for all stock movements. This will still allow you to track inventory accurately without adding unnecessary complexity.

---

## **9\. Add currencies and bank accounts**

* Add any **currencies** your business uses (e.g., IDR, USD)

💱 **Note:**

* 1C:Jet does **not include automatic exchange rate loading**. If you need current rates from an external source, you'll need to create a custom integration using 1C language.  
* For any currency **other than your base (presentation) currency** — defined in your company details (see Point 4\) — you must **manually input exchange rates** so the system can recalculate amounts into the base currency.  
  → By default, the system sets the rate to **1**, which may lead to inaccurate reports if not corrected.

**![][image36]![][image37]**

* Set up your **cash and bank accounts** so you can record payments and receipts

You’ll be able to view **detailed turnover and balances** for each account, with full breakdowns by:

* Operation type

  * Document reference (and all data inside it)

  * Date and amount

  * Currency

This gives you complete visibility into your company’s cash flow and helps with reconciliation and auditing.

![][image38]

![][image39]

---

## **10\. Choose a start date**

Decide the date when you'll **officially start using 1C:Jet** for your accounting.

🔔 **This is a very important step.**

* All **opening balances** (inventory, cash, bank, payables, receivables, etc.) as of this date must be entered using the appropriate *opening balance documents* (see next step).

* **From this date forward**, **all business documents** (sales, purchases, payments, etc.) must be entered into 1C:Jet.  
   → This ensures your records are **complete and accurate**, and that your financial and stock data stays up to date.

Failing to enter all documents starting from the chosen date will result in incomplete reports and inaccurate balances.

---

## **11\. Enter opening balances**

Before you start daily work, add the current balances as of your chosen start date:

* **Inventory**: Use an **Inventory increase** document (one for each warehouse)  
  📥 You can import inventory data from a file using the built-in import tool — a helpful option if you have a large number of items or warehouses. Just make sure related catalogs (products, warehouses, UOMs) are created beforehand

The **Price** field in the Inventory Increase document represents the **cost of the product**. This cost will:

* Be used to **calculate profit** when the item is sold

* Appear in the **Stock Statement report** and affect inventory valuation  
  .  
  ![][image40]  
  ![][image41]  
    
* **Cash and bank**: enter how much money is in each account  
  Use a **Bank Receipt** document with the operation type set to **Other** to input your bank account balances  
  Use a **Cash Receipt** document with the operation type **Other** for your cash-on-hand balances  
     
  These document types allow you to record balances as incoming funds without linking them to a specific customer or sale.  
    
  ![][image42]  
  ![][image43]

* **Receivables and payables**

1C:Jet does **not have a dedicated opening balance document** for AR/AP. Instead:

* Use a **Sales Invoice** to register **receivables**

  * Use a **Supplier Invoice** to register **payables**

  * Create a placeholder product (with service type) (e.g., `"Opening balances input"`) and use it in these documents

  * Set the document **date before the Start Date** to avoid affecting your actual sales or purchase reports

  ![][image44]

  ![][image45]

* **Customer/supplier advances**  
  To register advances from customers or prepayments to suppliers, use:  
* **Bank Receipt** or **Cash Receipt** — for advances **from customers**

* **Bank Payment** or **Cash Payment** — for advances **to suppliers**

  📝 Leave the Document field empty — this tells the system it's an advance, not a payment linked to an existing invoice.  
  ![][image46]

Use built-in reports to double-check that everything is correct, including the **Supplier Balance** and **Customer Balance** reports to verify payables and receivables.

---

## **12\. Add users to the infobase**

Now that your base is configured and opening balances are in place, it’s time to add users who will work in the system.

👥 **To add users:**

* Open the infobase in **Enterprise Mode**

* Go to **Administration → Users**

* Create a new user for each person who needs access

---

## **13\. Learn the key processes**

Once your setup is complete, you’re ready to explore the main features of 1C:Jet:

* Buying goods or services

* Making sales

* Receiving and sending payments

* Transferring goods between warehouses

* Viewing reports

* Calculating costs

---

## **14\. Customize as you go**

1C:Jet is flexible. You can:

* Add your own print templates for invoices

* Choose which reports to use regularly

* Set up reminders for objects

* Learn about advanced features like deleting test data or customising lists

---

## **That’s it\!**

You're now ready to start using 1C:Jet to manage your business. The setup takes just a short time, and once it’s done, you’ll have a clear view of your sales, purchases, inventory, and cash flow — all in one place.

If you get stuck or want to learn more, check out our GitHub page or ask the community for help.

[image1]: https://github.com/user-attachments/assets/933f0906-8993-4220-a807-9a7ac83078d2
[image2]: https://github.com/user-attachments/assets/7b7ccca7-bfdd-4466-8c46-3e6400e94196 
[image3]: https://github.com/user-attachments/assets/22db0f59-1637-4fde-9788-2b879be3aa77
[image4]: https://github.com/user-attachments/assets/0083ab22-9244-4723-b018-93069f05db16
[image5]: https://github.com/user-attachments/assets/2333428b-004a-4532-a60a-fa255a533546
[image6]: https://github.com/user-attachments/assets/1f88c013-c331-4828-9a92-fab62f6b5a62
[image7]: https://github.com/user-attachments/assets/b1e76afe-cbe4-45cc-8e10-417b0addf83c
[image8]: https://github.com/user-attachments/assets/a0b5aebf-2dcf-4b01-b862-6c5a505ad8cc
[image9]: https://github.com/user-attachments/assets/17f05e00-d23c-4266-ba85-add5c9f0260d
[image10]: https://github.com/user-attachments/assets/5c1a22a2-e251-42e0-9e00-954e6d6d329b
[image11]: https://github.com/user-attachments/assets/1e035599-a23c-4974-b244-6faccaf69c22
[image12]: https://github.com/user-attachments/assets/941285fe-9b68-4e00-841e-27e13028f9fe
[image13]: https://github.com/user-attachments/assets/3b5f46c3-b72e-4d32-bde0-0b4e927fcdd5
[image14]: https://github.com/user-attachments/assets/4b61c359-e19f-4a16-9880-5335a4473b66
[image15]: https://github.com/user-attachments/assets/4b5d3e6d-2b6c-4b58-9ba0-8643dfaebbbb
[image16]: https://github.com/user-attachments/assets/ff9d4dd2-975b-4c93-be81-7f2f36f0bb45
[image17]: https://github.com/user-attachments/assets/0c6758bb-6fce-493e-ab32-5fa05cbc3434
[image18]: https://github.com/user-attachments/assets/fec3e6f7-7815-47c5-9bb1-bd285f87fc79
[image19]: https://github.com/user-attachments/assets/e4a4fab8-ee83-4fa5-abdc-19971b631f87
[image20]: https://github.com/user-attachments/assets/1d0af1f3-719d-4113-aa13-10189f19a68e
[image21]: https://github.com/user-attachments/assets/ef859858-b740-4153-ab03-62e078c0eb60
[image22]: https://github.com/user-attachments/assets/d048dcb1-82a8-4e67-926b-b28925a217b5
[image23]: https://github.com/user-attachments/assets/b42604dd-5d29-4ccc-a17f-1ae29b737f39
[image24]: https://github.com/user-attachments/assets/b22253e8-7b69-4bee-9457-773c4fc53097
[image25]: https://github.com/user-attachments/assets/cf2d4683-9b3b-466e-8670-383e03add0d5
[image26]: https://github.com/user-attachments/assets/160a1aa2-74c4-4507-92f5-2fac648a5c0d
[image27]: https://github.com/user-attachments/assets/44fd8121-8c46-4eeb-b8ed-56b81c473668
[image28]: https://github.com/user-attachments/assets/8ca24ef2-25fd-49a2-a351-8ce9ab7e4479
[image29]: https://github.com/user-attachments/assets/267f4e9d-2945-4e1a-a4b1-29b0da4d1725
[image30]: https://github.com/user-attachments/assets/30a1acca-8351-4840-b3b9-b98a45de6de4
[image31]: https://github.com/user-attachments/assets/e8c87365-67c5-412b-8e49-8c3a38fe073f
[image32]: https://github.com/user-attachments/assets/70e10564-49ef-4525-9ddd-6a5330e959d7
[image33]: https://github.com/user-attachments/assets/ac21ae02-6551-44f7-b457-07fcfd6c2bad
[image34]: https://github.com/user-attachments/assets/a524e09f-1444-4664-bf46-cf00de34a48d
[image35]: https://github.com/user-attachments/assets/857b4d58-6cd7-45ae-af3a-02b57a6f8b83
[image36]: https://github.com/user-attachments/assets/37b53e50-fa1e-472c-9ba7-039a380b64e7
[image37]: https://github.com/user-attachments/assets/52b34b22-9237-42fb-8da1-ccbb119916d9
[image38]: https://github.com/user-attachments/assets/e2c1f3ad-0426-460c-b913-7b55ed15d3fc
[image39]: https://github.com/user-attachments/assets/60a91adb-f34a-4a0e-b8c5-085c22f149e1
[image40]: https://github.com/user-attachments/assets/cf709db0-60e7-4982-8fed-01cd0a715e7c
[image41]: https://github.com/user-attachments/assets/ae0e7fae-b41e-4cbf-a0e2-fe52f35954c4
[image42]: https://github.com/user-attachments/assets/ca43ca28-b084-49b1-b34a-7c1f40395b2f
[image43]: https://github.com/user-attachments/assets/90753efb-3427-4a11-91a9-384ddbef6aeb
[image44]: https://github.com/user-attachments/assets/ac993a05-1313-4965-912c-1735bab0fec2
[image45]: https://github.com/user-attachments/assets/0eb1ee45-2cb5-4f26-82a2-1f7c3bf39403
[image46]: https://github.com/user-attachments/assets/79437b1e-1325-4344-b105-fc42304a160a