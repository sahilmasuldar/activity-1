#include <stdio.h>
int main() {
    int door;
    printf("Enter 0 for close the door and 1 for open (1 = open, 0 = close): ");
    scanf("%d", &door);

   if (door == 1) {
        printf("Door Open\n");
    } else {
        printf("Door Close\n");
    }

   return 0;
}
