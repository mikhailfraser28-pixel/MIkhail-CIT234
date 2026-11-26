
#include <iostream>
#include <string>
#include <iomanip>
using namespace std;

// ==============================
// PRODUCT STRUCTURE
// ==============================
struct Product {
    int id;
    string name;
    double price;
    int quantity;
    Product* next;
};

Product* head = nullptr;


// ==============================
// FIND PRODUCT
// ==============================
Product* findProduct(int id) {

    Product* current = head;

    while (current != nullptr) {

        if (current->id == id) {
            return current;
        }

        current = current->next;
    }

    return nullptr;
}


// ==============================
// PAUSE SCREEN
// ==============================
void pauseScreen() {

    cout << "\nPress Enter to continue...";

    cin.ignore();
    cin.get();
}


// ==============================
// ADD PRODUCT
// ==============================
void addProduct() {

    cout << "\n====================================\n";
    cout << "          ADD NEW PRODUCT\n";
    cout << "====================================\n";

    Product* newProduct = new Product;

    cout << "Enter product ID: ";
    cin >> newProduct->id;

    // Check if ID already exists
    if (findProduct(newProduct->id) != nullptr) {

        cout << "\nERROR: That product ID already exists.\n";

        delete newProduct;

        pauseScreen();

        return;
    }

    cin.ignore();

    cout << "Enter product name: ";
    getline(cin, newProduct->name);

    cout << "Enter price: $";
    cin >> newProduct->price;

    cout << "Enter quantity: ";
    cin >> newProduct->quantity;

    newProduct->next = nullptr;


    // Add product to linked list
    if (head == nullptr) {

        head = newProduct;
    }
    else {

        Product* current = head;

        while (current->next != nullptr) {

            current = current->next;
        }

        current->next = newProduct;
    }

    cout << "\nSUCCESS: Product added successfully!\n";

    pauseScreen();
}


// ==============================
// DISPLAY INVENTORY
// ==============================
void displayProducts() {

    cout << "\n============================================================\n";
    cout << "                    CURRENT INVENTORY\n";
    cout << "============================================================\n";

    if (head == nullptr) {

        cout << "\nInventory is currently empty.\n";

        pauseScreen();

        return;
    }


    cout << left
         << setw(8) << "ID"
         << setw(20) << "Product"
         << setw(12) << "Price"
         << setw(10) << "Stock"
         << "\n";

    cout << "------------------------------------------------------------\n";


    Product* current = head;

    while (current != nullptr) {

        cout << left
             << setw(8) << current->id
             << setw(20) << current->name
             << "$"
             << setw(11)
             << fixed
             << setprecision(2)
             << current->price
             << setw(10)
             << current->quantity
             << "\n";

        current = current->next;
    }

    cout << "============================================================\n";

    pauseScreen();
}


// ==============================
// RECORD SALE
// ==============================
void makeSale() {

    cout << "\n====================================\n";
    cout << "             RECORD SALE\n";
    cout << "====================================\n";

    int id;
    int quantity;

    cout << "Enter product ID: ";
    cin >> id;


    // Find product
    Product* product = findProduct(id);

    if (product == nullptr) {

        cout << "\nERROR: Product not found.\n";

        pauseScreen();

        return;
    }


    cout << "\nProduct: " << product->name << "\n";
    cout << "Current stock: " << product->quantity << "\n";


    cout << "\nEnter quantity sold: ";
    cin >> quantity;


    // Check quantity
    if (quantity <= 0) {

        cout << "\nERROR: Quantity must be greater than 0.\n";

        pauseScreen();

        return;
    }


    if (quantity > product->quantity) {

        cout << "\nERROR: Not enough stock available.\n";
        cout << "Available stock: "
             << product->quantity
             << "\n";

        pauseScreen();

        return;
    }


    // Reduce stock
    product->quantity -= quantity;


    double total = product->price * quantity;


    cout << "\n====================================\n";
    cout << "           SALE SUCCESSFUL!\n";
    cout << "====================================\n";

    cout << "Product:       "
         << product->name
         << "\n";

    cout << "Quantity sold: "
         << quantity
         << "\n";

    cout << "Total:         $"
         << fixed
         << setprecision(2)
         << total
         << "\n";

    cout << "Remaining:     "
         << product->quantity
         << "\n";


    pauseScreen();
}


// ==============================
// LOW STOCK REPORT
// ==============================
void lowStockReport() {

    cout << "\n====================================\n";
    cout << "           LOW-STOCK REPORT\n";
    cout << "====================================\n";


    const int MAX_PRODUCTS = 100;

    // Temporary array for low-stock products
    Product* items[MAX_PRODUCTS];

    int count = 0;


    // Go through the linked list
    Product* current = head;

    while (current != nullptr && count < MAX_PRODUCTS) {

        // Products with 5 or fewer units
        if (current->quantity <= 5) {

            items[count] = current;

            count++;
        }

        current = current->next;
    }


    // No low-stock products
    if (count == 0) {

        cout << "\nNo low-stock products found.\n";

        pauseScreen();

        return;
    }


    // ==============================
    // INSERTION SORT
    // ==============================

    for (int i = 1; i < count; i++) {

        Product* key = items[i];

        int j = i - 1;


        while (j >= 0 &&
               items[j]->quantity > key->quantity) {

            items[j + 1] = items[j];

            j--;
        }


        items[j + 1] = key;
    }


    // ==============================
    // DISPLAY REPORT
    // ==============================

    cout << "\nProducts with 5 or fewer units:\n\n";


    cout << left
         << setw(8) << "ID"
         << setw(20) << "Product"
         << setw(10) << "Stock"
         << "\n";


    cout << "----------------------------------------\n";


    for (int i = 0; i < count; i++) {

        cout << left
             << setw(8)
             << items[i]->id

             << setw(20)
             << items[i]->name

             << setw(10)
             << items[i]->quantity

             << "\n";
    }


    cout << "====================================\n";


    pauseScreen();
}


// ==============================
// CLEAN UP MEMORY
// ==============================
void cleanup() {

    while (head != nullptr) {

        Product* temp = head;

        head = head->next;

        delete temp;
    }
}


// ==============================
// MAIN MENU
// ==============================
int main() {

    int choice;


    do {

        cout << "\n\n";

        cout << "==============================================\n";
        cout << "       SMALL BUSINESS INVENTORY SYSTEM\n";
        cout << "==============================================\n";

        cout << "\n";

        cout << "  1. Add Product\n";
        cout << "  2. View Inventory\n";
        cout << "  3. Record Sale\n";
        cout << "  4. Low-Stock Report\n";
        cout << "  0. Exit\n";

        cout << "\n";

        cout << "----------------------------------------------\n";

        cout << "  Enter your choice: ";

        cin >> choice;


        switch (choice) {

            case 1:
                addProduct();
                break;


            case 2:
                displayProducts();
                break;


            case 3:
                makeSale();
                break;


            case 4:
                lowStockReport();
                break;


            case 0:

                cout << "\n==============================================\n";
                cout << "       Thank you for using the system!\n";
                cout << "==============================================\n";

                break;


            default:

                cout << "\nERROR: Invalid option.\n";
                cout << "Please choose a number from 0 to 4.\n";

                pauseScreen();
        }


    } while (choice != 0);


    // Free memory
    cleanup();


    return 0;
}
