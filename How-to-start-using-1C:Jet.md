# **How to start using 1C:Jet - a step-by-step guide for new users**

## **1\. Create a shortcut to open your 1C:Jet base**

To make it easier to open 1C:Jet with your specific database, create a shortcut with pre-filled launch parameters. This saves time and helps less experienced users avoid mistakes.

This step is **optional**, but highly recommended for convenience.

### **How to create a shortcut:**

1. Right-click on your desktop and choose **New → Shortcut**.

2. In the shortcut path, enter the correct command depending on your setup.

   ### **For file-based database:**

   `"C:\Program Files\1cv8\<version>\bin\1cv8.exe" enterprise /F"E:\base\Jet"`

   `"C:\Program Files\1cv8\<version>\bin\1cv8.exe"`  is the path to your 1C platform.  
   `F` stands for file-based access.  
   `E:\base\Jet` is the path to your 1C information database.

You can also include the username and password:

`"C:\Program Files\1cv8\<version>\bin\1cv8.exe" enterprise /F"E:\base\Jet" /N"Administrator" /P""`

`N` is the user name.  
`P` is the password (leave empty if not required).

### **For server-based database:**

`"C:\Program Files\1cv8\<version>\bin\1cv8.exe" enterprise /S"Srv\JetBase"`

`"C:\Program Files\1cv8\<version>\bin\1cv8.exe"`  is the path to your 1C platform.  
`S` stands for server connection.  
`Srv` is the name of the computer where the 1C server is installed  
`JetBase`is the name of the information database.

### **Final step:**

3. Name your shortcut (e.g., **1C-Jet**).

4. Double-click it anytime to open your base directly with preconfigured credentials.

**Why this matters**: Having a shortcut saves time and ensures that you or your team members always open the correct base.

![][image1]  
![][image2]  
![][image3]

![][image4]  
---

## **2\. Set up panels, sections, and customize your workspace**

After connecting to your 1C database in 1C:Jet, it’s important to adjust the interface to match your role and daily tasks. You can tailor what you see and how you interact with documents and reports.

This step is **optional**, but highly recommended for convenience.

### **Customize panels**

* Open the  **Settings → Panel settings** menu.

* Arrange your panels so you can quickly access what you use most.  
  ![][image5]  
  ![][image6]

### **Customize sections (subsystems)**

To make your workspace more relevant and easier to navigate:

* Go to **Settings → Sections panel setup**

* **Hide unused subsystems** that you don’t work with (e.g., Administration, Company, Warehouses).

* Keep only what you need: Sales, Purchases, Cash management, etc.

This reduces visual clutter and helps users focus on the core accounting functions they use daily.

You can always re-enable hidden sections later if your role or tasks change.

![][image7]

### **Add items to favorites / use the history panel**

If there are reports or documents you use often:

* Simply **click the star icon ⭐ near the item name** (in the list or on the open tab).

* The item will be added to the **Favorites** panel for one-click access.

This is a great way to build a personalized workspace with just the tools you need.

The **History** panel keeps track of recently opened documents and reports, so you can:

* Quickly return to items you worked with earlier

* Avoid searching or reconfiguring filters multiple times

This is especially useful for tasks you return to several times a day.

### **Customize forms**

You can adjust how forms look and what fields are visible.

#### **Using Change Form:**

* In any open document or catalog, click **More actions → Change form**.

* You can:

  * **Add or remove fields**

  * **Reorder fields**

  * **Hide unused fields**

  * **Save your customized layout** for future use

This is useful when you only need to work with a few specific fields.

![][image8]

![][image9]

#### **In list forms (e.g., document journals):**

* Use the  **More actions → Configure list**. to:

  * Apply filters (e.g., by date, user, document type)

  * Group items by attributes like counterparty or warehouse

  * Change sorting and appearance

![][image10]

![][image11]

![][image12]

![][image13]

![][image14]

This allows you to create powerful overviews tailored to how you work — for example, grouping all sales by manager or showing only invoices from this month.

---

## **3\. Register a purchase — Supplier invoice**

When goods arrive from a supplier:

* Go to **Purchases → Supplier Invoices**.

* Click **“Create”** and fill in:  
  * **Supplier**  
  * **Invoice date**  
  * **Invoice currency**  
  * **Warehouse**  
  * **Items received** (select from the product list or create new items)  
  * **Quantities, prices, and VAT if applicable**

This records the obligation to pay the supplier and adds the items to inventory.

---

## **4\. Advance clearing — link advance payment to invoice**

If you’ve already paid an advance to the supplier:

* Open the **Supplier invoice** you just created.

* In the **"Advance clearing"** tab, click **“Select”**.

* Select the previously issued **advance payment** document (Bank payment or Cash voucher).

* The advance amount will offset the invoice total.

**Why this is important**: This ensures accurate supplier balances and correct cash flow records.

---

## **5\. Check reports: purchases, stock statement, and supplier balances**

Navigate to **Purchases → Purchases** to view:

* Total purchases by supplier or product

* Incoming stock quantities and amounts

Then open **Warehouse → Stock statement** to monitor current product availability. Use **Purchases → Supplier balance** to verify what you owe and what has been paid.

These reports help you stay on top of supply levels and manage payables efficiently.

---

## **6\. Send remaining payment — cash voucher**

If you need to pay the supplier the balance after applying an advance:

* Open the **Supplier invoice** you want to pay for.

* Click **Generate → Cash voucher**.

* Enter the amount paid and payment date.

The system updates both the supplier balance and your cash/bank accounts.

---

## **7\. Transfer products — Inventory transfer**

To move goods between warehouses:

* Open **Warehouse → Inventory transfers**.

* Specify:

  * **Source and destination locations**

  * **Items and quantities moved**

This keeps your inventory records accurate across locations.

---

## **8\. Register a sale — Sales invoice**

When products are sold:

* Go to **Sales → Sales Invoices**.

* Fill in:  
  * **Customer**  
  * **Document date**  
  * **Sale currency**  
  * **Warehouse**   
  * **Products sold**  
  * **Quantities, prices, VAT**

This deducts goods from stock and creates accounts receivable.

---

## **9\. Check sales and profit reports**

To analyze performance:

* Open **Sales** **→ Sales** for detailed sales by item, customer, or period.

* Use **Sales** **→ Profit on sales** to view:

  * Revenue

  * Cost of goods sold

This allows you to evaluate your most profitable products and customers.

---

## **10\. Register incoming payment — Bank receipt (overpayment scenario)**

If a customer pays more than expected:

* Go to **Cash management → Bank Receipts**.

* Click **“Create”** and enter the payment details:

  * **Customer**

  * Full **amount** received

  * In the **Payment details** table:

* Line 1: Link the payment to the corresponding **Sales Invoice** and enter the exact invoice amount.

* Line 2: Add another row for the excess amount.

  * Leave the Document field empty — this tells the system the amount is an advance.

This way, the system:

* Closes the existing invoice

* Registers the remaining amount as an **advance payment (prepayment)**

Go to **Sales → Customer balance**

* View:

  * Outstanding debts

  * Registered advances

This helps ensure smooth reconciliation and future invoice handling.

---

## **Final**

With these 10 steps, you can confidently begin working with 1C:Jet. From the moment you record your first supplier invoice to checking your sales profitability, the application and platform are built to make your accounting workflow faster and more transparent.

[image1]: https://github.com/user-attachments/assets/9f26693e-7eb2-4906-b920-7d873a8c16e6
[image2]: https://github.com/user-attachments/assets/a4c8abeb-9ae3-46f8-8b31-c64a386ccedb
[image3]: https://github.com/user-attachments/assets/2483cafb-89dc-43e2-ace0-808a65fc0030
[image4]: https://github.com/user-attachments/assets/d8dc21e8-ff6d-48cc-8060-157c64b77193
[image5]: https://github.com/user-attachments/assets/c7a0e0fe-ac42-456d-9e72-53acf6d5f5fb
[image6]: https://github.com/user-attachments/assets/82b2dfb9-4f41-40d4-9b16-093f3f17c301
[image7]: https://github.com/user-attachments/assets/f6c8db8d-9968-4cbb-a501-ce6ac03960a1
[image8]: https://github.com/user-attachments/assets/2bf90965-db7e-40ba-b286-0716a6797ef7
[image9]: https://github.com/user-attachments/assets/e1866363-9a77-4ffd-8c42-9d330c2c2e5d
[image10]: https://github.com/user-attachments/assets/9c246c28-3be7-451e-9828-64e8b383c5ec
[image11]: https://github.com/user-attachments/assets/3f097780-1947-4681-a9c3-621fdcf4677a
[image12]: https://github.com/user-attachments/assets/d9925940-b3c2-487e-995b-6432a1ba0cd5
[image13]: https://github.com/user-attachments/assets/077a41e9-fee6-43ec-81cf-7d19c1176bb3
[image14]: https://github.com/user-attachments/assets/98c66a3f-f6a6-4976-ae02-4883a0eb9280