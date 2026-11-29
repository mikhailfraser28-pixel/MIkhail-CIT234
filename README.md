# Small Business Inventory and Sales

## Project Overview

The **Small Business Inventory and Sales** application is a simple C++ command-line program designed to help small businesses manage their inventory and record sales.

The application allows a user to add products, view the current inventory, record sales, and generate a low-stock report. The low-stock products are sorted from the lowest quantity to the highest quantity so that products that may need to be restocked can be identified easily.

This project was created for **CIT234 – Data Structures and Algorithms**.

---

## Problem

Small businesses may use paper records or other manual methods to keep track of their products and sales. This can make it difficult to know the exact amount of stock available and can lead to mistakes when recording sales.

The application provides a simple computerized way to manage these tasks.

---

## Features

The application provides the following features:

1. **Add Product**
   - Add a product to the inventory.
   - Enter the product ID, name, price, and quantity.

2. **View Inventory**
   - Display all products currently stored in the inventory.
   - Shows the product ID, name, price, and stock quantity.

3. **Record Sale**
   - Search for a product using its ID.
   - Enter the quantity sold.
   - Automatically reduce the product's stock.
   - Calculate and display the total sale amount.

4. **Low-Stock Report**
   - Find products that meet the low-stock condition.
   - Temporarily store the selected products in an array.
   - Sort the products from the lowest stock quantity to the highest.
   - Display the sorted low-stock products.

---

## Data Structures

### 1. Singly Linked List

The singly linked list is used to store the main inventory.

Each product is stored in a node containing:

- Product ID
- Product name
- Price
- Quantity
- Pointer to the next product

The linked list allows the program to move through the products one at a time.

### 2. Array

An array is used as temporary storage for the low-stock report.

The program checks the linked list and places products that meet the low-stock condition into the temporary array.

The array is then used by the sorting algorithm to arrange the low-stock products.

---

## Algorithm

### Insertion Sort

The project uses **Insertion Sort** to arrange the low-stock products.

The products are sorted by their quantity, starting with the lowest quantity.

For example:

```text
Before sorting:
Fanta - 4
Water - 2
Juice - 5

After sorting:
Water - 2
Fanta - 4
Juice - 5
```

Insertion Sort was selected because it is simple to understand and implement and is suitable for the relatively small list of low-stock products used by the application.

---

## Program Structure

The main parts of the program are:

| Function | Purpose |
|---|---|
| `findProduct()` | Searches for a product using its ID |
| `addProduct()` | Adds a new product to the linked list |
| `displayProducts()` | Displays all inventory products |
| `recordSale()` | Records a sale and reduces stock |
| `lowStockReport()` | Finds, sorts, and displays low-stock products |
| `cleanup()` | Frees the memory used by the linked list |
| `main()` | Displays the menu and controls the program |

---

## Menu

When the program starts, the user is presented with the following menu:

```text
========================================
      SMALL BUSINESS INVENTORY APP
========================================
1. Add Product
2. View Inventory
3. Record Sale
4. Low-Stock Report
0. Exit
----------------------------------------
Enter your choice:
```

The user selects an option by entering the corresponding number.

---

## How to Run

### Using OnlineGDB

1. Open OnlineGDB.
2. Select **C++** as the programming language.
3. Copy the contents of `inventory_sales.cpp`.
4. Paste the code into the editor.
5. Click **Run**.
6. Use the menu to test the different features.

### Using a C++ Compiler

The program can also be compiled using a standard C++ compiler such as `g++`.

Example:

```bash
g++ inventory_sales.cpp -o inventory_sales
```

Then run:

```bash
./inventory_sales
```

---

## Example Test Data

The following products can be used to test the application:

| ID | Product | Price | Quantity |
|---|---|---:|---:|
| 1 | Sprite | $2.50 | 10 |
| 2 | Fanta | $2.75 | 4 |
| 3 | Water | $1.50 | 2 |
| 4 | Juice | $3.00 | 7 |

After adding these products, select **Low-Stock Report** to see the products that meet the low-stock condition.

---

## Complexity

Some of the main operations have the following time complexity:

| Operation | Time Complexity |
|---|---|
| Add Product | O(n) |
| Find Product | O(n) |
| Record Sale | O(n) |
| Low-Stock Report | O(n²) worst case |
| Insertion Sort | O(n²) worst case |

The `O(n²)` worst-case complexity for the low-stock report comes from the Insertion Sort portion of the operation.

---

## Limitations

The current version of the application has some limitations:

- Data is not permanently saved when the program closes.
- It is a command-line application rather than a graphical application.
- There is no user login system.
- There is no database.
- There is no supplier management feature.
- The current program is designed as a simple prototype for the project.

---

## Future Improvements

Future versions could include:

- Saving inventory to a file or database.
- Editing and deleting products.
- Sales history.
- Supplier information.
- User accounts and login.
- A graphical user interface.
- Better input validation.
- A web or mobile version.

---

## Technologies Used

- **Programming Language:** C++
- **Development Environment:** OnlineGDB / C++ compiler
- **Data Structures:** Singly Linked List, Array
- **Algorithm:** Insertion Sort

---

## Project Purpose

This project demonstrates how data structures and algorithms can be applied to solve a simple real-world business problem.

The project specifically demonstrates the use of a **singly linked list for inventory management**, an **array for temporarily storing low-stock products**, and **Insertion Sort for organizing the low-stock report**.

---

## Author

**Student:** [Mikhail Fraser]

**Course:** CIT234 – Data Structures and Algorithms

**Project:** Small Business Inventory and Sales

