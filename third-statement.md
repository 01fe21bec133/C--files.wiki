3. Write a C program to multiply two Matrices, use user-defined functions to perform the following tasks a. Reading of matrix b. Printing of matrix c. Mulitplication of matrix (using pointers as arguments to these functions only)

#include <stdio.h>

int i,j,k;

void read(int [ma[]](https://github.com/V-01fe21bec107/C-Files/wiki/10), int row, int column) {

printf("\nEnter elements: \n");

for ( i = 0; i < row; ++i)
 {
   for ( j = 0; j < column; ++j)
    {
      printf("Enter a%d%d: ", i + 1, j + 1);
      scanf("%d", &ma[i][j]);
   }
}
}

void multiply(int [a[]](https://github.com/V-01fe21bec107/C-Files/wiki/10),int [b[]](https://github.com/V-01fe21bec107/C-Files/wiki/10),int [c[]](https://github.com/V-01fe21bec107/C-Files/wiki/10),int r1, int c1, int r2, int c2)

{

for ( i = 0; i < r1; ++i)
{
   for (j = 0; j < c2; ++j)
{
      c[i][j] = 0;
 }
}
for (i = 0; i < r1; ++i)
 {
   for (j = 0; j < c2; ++j)
    {
      for ( k = 0; k < c1; ++k)
      {
         c[i][j] += a[i][k] * b[k][j];
      }
   }
}
}

void display(int [c[]](https://github.com/V-01fe21bec107/C-Files/wiki/10), int row, int column)

{

  printf("\nOutput Matrix:\n");
  for ( i = 0; i < row; ++i)
       {
     for ( j = 0; j < column; ++j)
     {
        printf("%d  ", c[i][j]);
        if (j == column - 1)
           printf("\n");
     }
  }
}

int main(){

int a[10][10], b[10][10], c[10][10], r1, c1, r2, c2;
printf("Enter rows and column for the first matrix: ");
scanf("%d %d", &r1, &c1);
printf("Enter rows and column for the second matrix: ");
scanf("%d %d", &r2, &c2);
while (c1 != r2)
 {
   printf("Error! Enter rows and columns again.\n");
   printf("Enter rows and columns for the first matrix: ");
   scanf("%d%d", &r1, &c1);
   printf("Enter rows and columns for the second matrix: ");
   scanf("%d%d", &r2, &c2);
}
read(a, r1, c1);
read(b, r2, c2);
multiply

(a, b, c, r1, c1, r2, c2);
display(c, r1, c2);

return 0;
}