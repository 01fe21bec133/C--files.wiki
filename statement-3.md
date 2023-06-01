*  Write a C program to multiply two Matrices, use user-defined functions to perform the following tasks a. Reading of matrix b. Printing of matrix c. Mulitplication of matrix 

#include<stdio.h>

#define row 10

#define col 10

void read_ele(int a[row][col],int r,int c)

{
 
    int i,j;
    for(i=0;i<r;i++)
    {
        for(j=0;j<c;j++)
        {
            scanf("%d",&a[i][j]);
        }
    }
}

void  multiplymatrix(int a[row][col],int r1, int c1,int b[row][col],int r2,int c2,int res[row][col])

{
   
    int i,j,k;
    for(i=0;i<r1;i++)
    {
        for(j=0;j<c2;j++)
        {
           for(k=0;k<c1;k++)
           {
               res[i][j]=res[i][j]+a[i][k]*b[k][j];
           }
        }
    }

}


void displaymatrix(int res[row][col],int r,int c)

{
    
    int i,j;
    for(i=0;i<r;i++)
    {
        for(j=0;j<c;j++)
        {
            printf("%d\t",res[i][j]);
        }
        printf("\n");
    }
}


int main()

{
   
    int a[row][col];
    int b[row][col];
    int res[row][col]={0};
    int r1,c1,r2,c2;
    printf("enter order the matrix a\n");
    scanf("%d%d",&r1,&c1);
    printf("enter the order of matrix b\n");
    scanf("%d%d",&r2,&c2);
    printf("enter the matrix elements\n");
    if(c1!=r2)
    {
        printf("not multiplication");
        return 0;
    }
    read_ele(a,r1,c1);
    read_ele(b,r2,c2);
    multiplymatrix(a,r1,c1,b,r2,c2,res);
    displaymatrix(res,r1,c2);
    return 0;

}
