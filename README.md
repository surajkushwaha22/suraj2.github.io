#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define MAX 100
#define GST_RATE 0.13   // 13% GST (Nepal)

struct Item {
    char name[50];
    float price;
    int quantity;
    float total;
};

void printHeader(int invoiceNo) {
    time_t t;
    time(&t);

    printf("\n===========================================\n");
    printf("           BIRLA GENERAL STORE\n");
    printf("        Pulchowk, Lalitpur, Nepal\n");
    printf("===========================================\n");
    printf("Invoice No: %d\n", invoiceNo);
    printf("Date: %s", ctime(&t));
    printf("-------------------------------------------\n");
}

int main() {
    struct Item cart[MAX];
    int count = 0, choice, invoiceNo = 1001;
    float subTotal = 0, gst = 0, discount = 0, grandTotal = 0;

    FILE *fp;

    while (1) {
        printf("\n====== BIRLA GENERAL STORE ======\n");
        printf("1. Add Item\n");
        printf("2. Remove Last Item\n");
        printf("3. Generate Bill\n");
        printf("4. Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice) {

        case 1:
            if (count >= MAX) {
                printf("Cart is full!\n");
                break;
            }

            printf("Enter Item Name: ");
            scanf(" %[^\n]", cart[count].name);

            printf("Enter Price: ");
            scanf("%f", &cart[count].price);

            printf("Enter Quantity: ");
            scanf("%d", &cart[count].quantity);

            cart[count].total = cart[count].price * cart[count].quantity;
            subTotal += cart[count].total;

            count++;
            printf("Item added successfully!\n");
            break;

        case 2:
            if (count > 0) {
                subTotal -= cart[count - 1].total;
                count--;
                printf("Last item removed!\n");
            } else {
                printf("Cart is empty!\n");
            }
            break;

        case 3:
            gst = subTotal * GST_RATE;

            printf("Enter Discount Amount: ");
            scanf("%f", &discount);

            grandTotal = subTotal + gst - discount;

            printHeader(invoiceNo);

            printf("Item\t\tPrice\tQty\tTotal\n");
            for (int i = 0; i < count; i++) {
                printf("%-15s\t%.2f\t%d\t%.2f\n",
                       cart[i].name,
                       cart[i].price,
                       cart[i].quantity,
                       cart[i].total);
            }

            printf("-------------------------------------------\n");
            printf("Sub Total: %.2f\n", subTotal);
            printf("GST (13%%): %.2f\n", gst);
            printf("Discount: %.2f\n", discount);
            printf("Grand Total: %.2f\n", grandTotal);
            printf("===========================================\n");

            // Save to file
            fp = fopen("bill.txt", "w");

            fprintf(fp, "BIRLA GENERAL STORE\n");
            fprintf(fp, "Invoice No: %d\n", invoiceNo);
            fprintf(fp, "---------------------------------\n");

            for (int i = 0; i < count; i++) {
                fprintf(fp, "%s  %.2f  %d  %.2f\n",
                        cart[i].name,
                        cart[i].price,
                        cart[i].quantity,
                        cart[i].total);
            }

            fprintf(fp, "---------------------------------\n");
            fprintf(fp, "Sub Total: %.2f\n", subTotal);
            fprintf(fp, "GST: %.2f\n", gst);
            fprintf(fp, "Discount: %.2f\n", discount);
            fprintf(fp, "Grand Total: %.2f\n", grandTotal);

            fclose(fp);

            printf("\nBill saved to bill.txt successfully!\n");
            invoiceNo++;
            break;

        case 4:
            printf("Thank you for visiting Birla General Store!\n");
            exit(0);

        default:
            printf("Invalid choice! Try again.\n");
        }
    }

    return 0;
}
