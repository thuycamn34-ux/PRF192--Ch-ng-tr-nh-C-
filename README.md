Viêt chuong trình đổi một số nguyên hệ 10 sang hệ 2. 
/* Chuong trinh nhap mot so he nguyen 10 va chuyen sang he 2 */
#include <stdio.h>

int main(void)
{
int i;
printf("Nhap vao mot so: ");
scanf("%d", &i);
printf("So ban vua nhap la: %d.\n", i); 
unsigned int value; 
char binary [33]; 
int index=32; 
printf("Nhap vao mot so nguyen he 10: "); 
if (scanf("%u, &value)  !=1) return 0; 

binary[index]= '\0' ; 
if (value ==0) {
    binary[ --index]= '0' ; 
} else {
    while (value > 0 && index >0) { 
        binary[ --index]=(value %2) ? '1' :'0'; 
        value /=2; 
    }
}    
} 
