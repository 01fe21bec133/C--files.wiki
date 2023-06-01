** 1)**
1.	Write a C program to read  text lines  from the following interfaces
a.	User input (maximum 10 lines to be read)
b.	Files
Use user-defined functions and display the longest line read. 
Do not use any inbuilt function. 




# WITHOUT USING FILES


#include<stdio.h>

#include<string.h>

void read(char asentence[][100],int n);
 
void display(char bsentence[][100],int n);

int length(char bsentence[]); 

void main()

{

    int n;
    char sentence[100][100]; // Change the declaration of the array
    printf("Enter the number of lines\n");
    scanf("%d",&n);
    getchar(); // Use getchar to clear the input buffer before calling gets
    read(sentence,n);
    display(sentence,n);
}

void read(char asentence[][100],int n)

{

     int i;
     for( i=0;i<n;i++)
    {
        gets(asentence[i]);
    }

}


void display(char bsentence[][100],int n)

{

    int i;
    int max,max1=0,k,c;
    for(i=0;i<n;i++)
    {
        c=i;
        max=length(bsentence[i]);
        if(max1<max)
        {
            max1=max;
            k=i;
        }
    }
    printf("\nThe largest string is \n");
    puts(bsentence[k]);
}

int length(char bsentence[])

{

    int i=0;
    while(bsentence[i]!='\0')
    {
        i++;
    }
    return i;
}




**2) **

# WITH USING FILES

#include<stdio.h>

#include<stdlib.h>


int string_length(char str[]);


int main()

{

    FILE *fp1,*fp2;

    int k=0,l=0,i=0,m,q;
    char str[10][1000],temp[1000];
    fp1=fopen("lineS1.txt","r");
    fp2=fopen("line.txt","w");
    if(fp1==NULL)

    {
        printf("File does not exist.\n");
        exit(0);
    }

    while(!feof(fp1))

    {
       fgets(str[i],1000,fp1);
       k=string_length(str[i]);
       if(l<k)
       {
           l=k;
           m=0;
           q=0;
           while(str[i][q]!='\0')
           {
               temp[m]=str[i][q];
               q++;
               m++;
           }
           temp[m]='\0';
       }

       fputs(str[i],fp2);
       puts(str[i]);
    }

    printf("\nThe longest line read is\n");
    puts(temp);
    fputs("\nThe longest line read is\n",fp2);
    fputs(temp,fp2);
    fclose(fp1);
    fclose(fp2);
    return 0;
}

int string_length(char str[])

{

    int k=0;
    while(str[k]!='\0')
    {
        k++;
    }
    return k;

}








