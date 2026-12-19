# Billing Management System

A desktop billing application for small stores and businesses. It manages products, records customer purchases, calculates discounts and generates itemized receipts, all backed by a Microsoft Access database.

## Screenshots

### Main interface

<img src="screenshots/home-page.PNG" alt="Main interface" width="700">

### Purchase entry and receipt

| Purchase entry | Receipt |
|---|---|
| <img src="screenshots/purchase-entry.PNG" alt="Purchase entry" width="380"> | <img src="screenshots/receipt.PNG" alt="Receipt" width="380"> |

### Product management

| Add product | Update price | Delete product |
|---|---|---|
| <img src="screenshots/add-product.PNG" alt="Add product" width="250"> | <img src="screenshots/update-price.PNG" alt="Update price" width="250"> | <img src="screenshots/delete-product.PNG" alt="Delete product" width="250"> |

### Input validation

<img src="screenshots/validation-error.PNG" alt="Validation error" width="380">

## About this project

The goal was to automate everyday billing work: keeping a product catalogue, recording what each customer buys, and producing a clear receipt with the right total. The app has a three-panel interface (purchase details, product management and receipt), so every task is available on one screen.

## Features

- Add new products with a name and price
- Update the price of an existing product
- Delete products from the catalogue
- Record purchases with purchase ID, customer ID, customer name, product and quantity
- Product name suggestions while typing, and the price is fetched automatically
- Generate an itemized receipt for any customer ID
- Automatic 5% discount when the bill total is 2000 or more
- Input validation and clear error messages
- Clear all fields with one button
- Data stored in a Microsoft Access database

## How the receipt works

For the selected customer, the receipt lists each product with its quantity and line total, then adds them up.

| Bill total | Discount |
|---|---|
| Less than 2000 | None |
| 2000 or more | 5% |

The receipt shows the date, customer ID and name, the item list, the total, the discount and the final total.

## Tech stack

- **Language:** Python 3
- **GUI:** CustomTkinter (with Tkinter)
- **Database:** Microsoft Access (`.accdb`)
- **Database connection:** pyodbc with the Microsoft Access ODBC driver
- **Project page:** HTML and CSS (`index.html`)

## Database

The database file `billing.system.accdb` contains two tables.

**PRODUCTS**

| Column | Description |
|---|---|
| product_name | Name of the product |
| product_price | Price of one unit |

**PURCHASES**

| Column | Description |
|---|---|
| purchase_id | ID of the purchase entry |
| customer_id | ID of the customer |
| customer_name | Name of the customer |
| product_name | Product that was bought |
| quantity | Number of units |
| product_price | Price of one unit at the time of purchase |

## Project structure

```
Billing-Management-System/
  main.py                 Application code (GUI and database logic)
  billing.system.accdb    Access database
  index.html              Project showcase page
  screenshots/            Screenshots used in this README and the project page
  README.md               Project documentation
```

## Getting started

### Requirements

- Windows
- Python 3.8 or newer
- Microsoft Access Database Engine (ODBC driver). Its bit version must match your Python (64-bit Python needs the 64-bit driver).

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/HadiqaShabbir/Billing-Management-System.git
   cd Billing-Management-System
   ```
2. Install the dependencies:
   ```bash
   pip install customtkinter pyodbc
   ```
3. Open `main.py` and set the path of the database on your computer in the `connect_db` function:
   ```python
   r'DBQ=C:\path\to\billing.system.accdb'
   ```
4. Run the app:
   ```bash
   python main.py
   ```

## How to use

1. **Add products:** In the Product Management panel, enter a product name and price, then click **Add Product**.
2. **Record a purchase:** In the Purchase Details panel, fill in the IDs, customer name, product and quantity, then click **Add Purchase**.
3. **Generate a receipt:** In the Receipt panel, enter a customer ID and click **Generate Receipt**.
4. **Update or delete:** Type a product name (suggestions will appear), then use **Update Price** or **Delete Product**.
5. Use **Clear All** to reset every field.

## Concepts used in this project

- **GUI development:** building a multi-panel desktop interface with CustomTkinter.
- **Database integration:** connecting to Microsoft Access with pyodbc and running SQL queries.
- **CRUD operations:** inserting, reading, updating and deleting records.
- **Parameterized queries:** passing values safely into SQL statements.
- **Input validation:** checking fields and showing helpful error messages.
- **Error handling:** using try, except and finally so the app and database connections fail safely.
- **Business logic:** calculating totals and applying a conditional discount.
- **Autocomplete:** filtering product names as the user types.
