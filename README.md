# Low-level-learning
#include<stdio.h>
#include<stdlib.h>
#include<string.h>


struct Category {
    int id;
    char name[30];
};
struct Account{
    int id;
    char name[30];
    float balance;
};

struct Transaction {
    int id;
    int catID;
    float amount;
    char date[15];
    char description[50];
};

//   open files
FILE* openFile(char *name, char *mode) {
    FILE *fp = fopen(name, mode);
    if (fp == NULL && strcmp(mode, "r") != 0) {
        printf("Error opening: %s\n", name);
        exit(0);
    }
    return fp;
}
struct User {
    char username[30];
    char password[20];
};

int loginSystem() {
    struct User u, temp;
    int choice, found = 0;
    
    printf("\n--- WELCOME ---\n1. Login\n2. Register\nChoice: ");
    scanf("%d", &choice);

    if (choice == 2) {
        FILE *fp = fopen("users.txt", "a");
        printf("Create Username: "); scanf("%s", u.username);
        printf("Create Password: "); scanf("%s", u.password);
        fprintf(fp, "%s %s\n", u.username, u.password);
        fclose(fp);
        printf("Registration Successful! Please login.\n");
    }

    
    FILE *fp = fopen("users.txt", "r");
    if (fp == NULL) {
        printf("No users registered yet!\n");
        return 0;
    }

    printf("\n--- LOGIN ---\nUsername: "); scanf("%s", u.username);
    printf("Password: "); scanf("%s", u.password);

    while (fscanf(fp, "%s %s", temp.username, temp.password) == 2) {
        if (strcmp(u.username, temp.username) == 0 && strcmp(u.password, temp.password) == 0) {
            found = 1;
            break;
        }
    }
    fclose(fp);

    if (found) {
        printf("\nLogin Successful! Welcome, %s.\n", u.username);
        return 1;
    } else {
        printf("\nInvalid Credentials!\n");
        return 0;
    }
}

// category
void addCategory() {
    struct Category c;
    FILE *fp = openFile("category.txt", "a+");
    printf("Enter Category ID and Name (e.g., 101 Food): ");
    scanf("%d %s", &c.id, c.name);
    fprintf(fp, "%d %s\n", c.id, c.name);
    fclose(fp);
    printf("Category Added!\n");
}

void displayCategories() {
    struct Category c;
    FILE *fp = fopen("category.txt", "r");
    if (fp == NULL) { printf("No categories found.\n"); return; }
    printf("\n--- Categories ---\nID\tName\n");
    while (fscanf(fp, "%d %s", &c.id, c.name) == 2)
        printf("%d\t%s\n", c.id, c.name);
    fclose(fp);
}
void updateCategory() {
    struct Category c;
    int id, found = 0;
    FILE *fp = fopen("category.txt", "r");
    FILE *temp = fopen("temp.txt", "w");
    if (fp == NULL) return;

    printf("Enter Category ID to update: ");
    scanf("%d", &id);
    while (fscanf(fp, "%d %s", &c.id, c.name) == 2) {
        if (c.id == id) {
            printf("Enter New Name for Category %d: ", id);
            scanf("%s", c.name);
            found = 1;
        }
        fprintf(temp, "%d %s\n", c.id, c.name);
    }
    fclose(fp); fclose(temp);
    remove("category.txt");
    rename("temp.txt", "category.txt");
    if (found) printf("Updated!\n"); else printf("Not found.\n");
}
void deleteCategory() {
    struct Category c;
    int id, found = 0;
    FILE *fp = fopen("category.txt", "r");
    
    if (fp == NULL) {
        printf("No category data found!\n");
        return;
    }

    FILE *temp = fopen("temp_cat.txt", "w");
    if (temp == NULL) {
        printf("Error creating temporary file!\n");
        fclose(fp);
        return;
    }

    printf("Enter Category ID to delete: ");
    scanf("%d", &id);

    
    while (fscanf(fp, "%d %s", &c.id, c.name) == 2) {
        if (c.id != id) {
            fprintf(temp, "%d %s\n", c.id, c.name);
        } else {
            found = 1; // found the target id
        }
    }

    fclose(fp);
    fclose(temp);

    remove("category.txt");
    rename("temp_cat.txt", "category.txt");

    if (found) {
        printf("Category ID %d deleted successfully!\n", id);
    } else {
        printf("Category ID %d not found.\n", id);
    }
}
// account


void addAccount() {
    struct Account a;
    FILE *fp = fopen("accounts.txt", "a+");
    printf("Enter Account ID, Name, Initial Balance: ");
    scanf("%d %s %f", &a.id, a.name, &a.balance);
    fprintf(fp, "%d %s %.2f\n", a.id, a.name, a.balance);
    fclose(fp);
    printf("Account Created Successfully!\n");
}

void displayAccounts() {
    struct Account a;
    FILE *fp = fopen("accounts.txt", "r");
    if (!fp) { printf("No accounts found. Create one first!\n"); return; }
    printf("\nID\tAccount Name\tCurrent Balance\n");
    printf("--------------------------------------\n");
    while (fscanf(fp, "%d %s %f", &a.id, a.name, &a.balance) == 3)
        printf("%d\t%-15sRs.%.2f\n", a.id, a.name, a.balance);
    fclose(fp);}

    void updateAccount() {
    struct Account a;
    int id, found = 0;
    FILE *fp = fopen("accounts.txt", "r");
    FILE *temp = fopen("temp_acc.txt", "w");
    
    if (!fp) { printf("No account file found.\n"); return; }

    printf("Enter Account ID to update: ");
    scanf("%d", &id);

    while (fscanf(fp, "%d %s %f", &a.id, a.name, &a.balance) == 3) {
        if (a.id == id) {
            printf("Enter New Name and New Balance: ");
            scanf("%s %f", a.name, &a.balance);
            found = 1;
        }
        fprintf(temp, "%d %s %.2f\n", a.id, a.name, a.balance);
    }
    fclose(fp); fclose(temp);
    remove("accounts.txt");
    rename("temp_acc.txt", "accounts.txt");

    if (found) printf("Account updated successfully!\n");
    else printf("Account ID not found.\n");
}

void deleteAccount() {
    struct Account a;
    int id, found = 0;
    FILE *fp = fopen("accounts.txt", "r");
    FILE *temp = fopen("temp_acc.txt", "w");
    
    if (!fp) { printf("No account file found.\n"); return; }

    printf("Enter Account ID to delete: ");
    scanf("%d", &id);

    while (fscanf(fp, "%d %s %f", &a.id, a.name, &a.balance) == 3) {
        if (a.id != id) {
            fprintf(temp, "%d %s %.2f\n", a.id, a.name, a.balance);
        } else {
            found = 1;
        }
    }
    fclose(fp); fclose(temp);
    remove("accounts.txt");
    rename("temp_acc.txt", "accounts.txt");

    if (found) printf("Account deleted successfully!\n");
    else printf("Account ID not found.\n");
}

// transaction operations CRUD 
void addTransaction() {
    struct Transaction t;
    FILE *fp = openFile("transaction.txt", "a+");
    printf("Enter TransID, CatID, Amount, Date(dd/mm/yy), Desc: ");
    scanf("%d %d %f %s %s", &t.id, &t.catID, &t.amount, t.date, t.description);
    fprintf(fp, "%d %d %.2f %s %s\n", t.id, t.catID, t.amount, t.date, t.description);
    fclose(fp);
    printf("Transaction Recorded!\n");
}
void viewAccountAudit() {
    struct Transaction t;
    int searchID, found = 0;
    float totalSpent = 0;

    printf("\n--- ACCOUNT AUDIT TOOL ---\n");
    printf("Enter Account ID to audit (e.g., 101): ");
    scanf("%d", &searchID);

    FILE *fp = fopen("transaction.txt", "r");
    if (!fp) {
        printf("No transaction history found.\n");
        return;
    }

    printf("\nHistory for Account ID: %d\n", searchID);
    printf("ID\tAmount\tDate\t\tDescription\n");
    printf("------------------------------------------\n");

   
    while (fscanf(fp, "%d %d %f %s %s", &t.id, &t.catID, &t.amount, t.date, t.description) == 5) {
        if (t.id == searchID) {
            printf("%d\tRs.%.2f\t%-10s\t%s\n", t.id, t.amount, t.date, t.description);
            totalSpent += t.amount;
            found = 1;
        }
    }

    if (!found) {
        printf("No transactions found for this account.\n");
    } else {
        printf("------------------------------------------\n");
        printf("TOTAL RECORDED EXPENDITURE: Rs. %.2f\n", totalSpent);
    }

    fclose(fp);
}
void displayTransactions() {
    struct Transaction t;
    FILE *fp = fopen("transaction.txt", "r");
    if (fp == NULL) { printf("No records found!\n"); return; }
    printf("\n--- Expense Log ---\nTID\tCId\tAmount\tDate\t\tDesc\n");
    while (fscanf(fp, "%d %d %f %s %s", &t.id, &t.catID, &t.amount, t.date, t.description) == 5)
        printf("%-5d\t%-5d\t%-8.2f\t%-20s\t%s\n", t.id, t.catID, t.amount, t.date, t.description);
    fclose(fp);
}

void deleteTransaction() {
    struct Transaction t;
    int id, found = 0;
    FILE *fp = fopen("transaction.txt", "r");
    FILE *temp = openFile("temp.txt", "w");
    if (fp == NULL) return;

    printf("Enter Transaction ID to delete: ");
    scanf("%d", &id);
    while (fscanf(fp, "%d %d %f %s %s", &t.id, &t.catID, &t.amount, t.date, t.description) == 5) {
        if (t.id != id)
            fprintf(temp, "%d %d %.2f %s %s\n", t.id, t.catID, t.amount, t.date, t.description);
        else
            found = 1;
    }
    fclose(fp); fclose(temp);
    remove("transaction.txt");
    rename("temp.txt", "transaction.txt");
    if (found) printf("Deleted successfully.\n"); else printf("ID not found.\n");
}

void updateTransaction() {
    struct Transaction t;
    int id, found = 0;
    FILE *fp = fopen("transaction.txt", "r");
    FILE *temp = openFile("temp.txt", "w");
    if (fp == NULL) return;

    printf("Enter Transaction ID to update: ");
    scanf("%d", &id);
    while (fscanf(fp, "%d %d %f %s %s", &t.id, &t.catID, &t.amount, t.date, t.description) == 5) {
        if (t.id == id) {
            printf("Enter New Amount, Date, Desc: ");
            scanf("%f %s %s", &t.amount, t.date, t.description);
            found = 1;
        }
        fprintf(temp, "%d %d %.2f %s %s\n", t.id, t.catID, t.amount, t.date, t.description);
    }
    fclose(fp); fclose(temp);
    remove("transaction.txt");
    rename("temp.txt", "transaction.txt");
    if (found) printf("Updated!\n"); else printf("ID not found.\n");
}

int main() {
    int ch, sub;
    if (!loginSystem()) {
        printf("Access Denied.\n");
        return 0;}
    while (1) { 
        printf("\n====== EXPENSE TRACKER ======\n");
        printf("1. Categories\n2. Accounts\n3. Transactions\n4. Exit\nChoice: ");
        if (scanf("%d", &ch) != 1) break; 

        if (ch == 1) {
            while (1) { 
                printf("\n-- CATEGORY MENU --\n1. Add\n2. Display\n3. Update\n4. Delete\n5. Back\nChoice: ");
                scanf("%d", &sub);
                
                if (sub == 1) addCategory();
                else if (sub == 2) displayCategories();
                else if (sub == 3) updateCategory();
                else if (sub == 4) deleteCategory();
                else if (sub == 5) {
                    break;
                }
                  
                 else {
                    printf("Invalid option!\n");
                }
            }
        }
        
        else if (ch == 2) {
            while (1) { 
                
                printf("\n-- ACCOUNT MENU --\n1. Add Account\n2. View Account\n3. Update Account\n4. Delete Account\n5. Back\nChoice:");
                scanf("%d", &sub);
                if (sub == 1) addAccount();
                else if (sub == 2) displayAccounts();
                else if (sub == 3) updateAccount();
                else if (sub == 4) deleteAccount();
                else break; //main menu
            }}
            
        
                
            
            else if(ch == 3){
                while(1) {
                    printf("\n-- TRANSACTION MENU --\n1. Account Audit\n2. Add\n3. Display\n4. Update\n5. Delete\n6.Back\nChoice: ");
                scanf("%d", &sub);
                
                if (sub == 1) viewAccountAudit();
                else if (sub == 2) addTransaction();
                else if (sub == 3) displayTransactions();
                else if (sub == 4) updateTransaction();
                else if (sub == 5) deleteTransaction();
                    else if(sub == 6){
                        break;
                    }
                else {
                    printf("Invalid option!\n");
                }
                }
            }
            
        
        else if (ch == 4) {
            printf("Exiting... Thanks!\n");
            exit(0); 
        } 
        else {
            printf("Invalid main choice!\n");
        }
    }
    return 0;
}
