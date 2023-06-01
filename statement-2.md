

2.	Re-wite the above program to find a pattern of letters in the set lines read from 
a.	User input (maximum 10 lines to be read)
b.	Files
Use user-defined functions and display the lines having the matched pattern of letters
Do not use any inbuilt function. 

Ah, Dear! could you and I with Fate conspire
	To grasp this sorry Scheme of Things entire,
	Would not we shatter it to bits -- and then 
	Re-mould it nearer to the Heart’s Desire

Use user-defined functions and display the lines having the matched pattern of letters
Pattern: “ould”
	
Ah, Dear! could you and I with Fate conspire
Would not we shatter it to bits -- and then 
Re-mould it nearer to the Heart’s Desire

**3.**

WITHOUT FILE


#include<stdio.h>

#include<stdlib.h>

int string_ould(char str[]);

int main()
{

    char str[10][100];
    int i,m,p=0,q=0;
    printf("Enter the lines\n");
    for(i=0;i<10;i++)
    {
        gets(str[i]);
    }
    printf("The lines containing the pattern 'ould' are\n");
    for(m=0;m<10;m++)
    {
      p=string_ould(str[m]);
      if(p==1)
      {
        puts(str[m]);
        q++;
      }
  }

if(q==0)

printf("ZERO. There are no lines with the pattern 'ould'\n");

return 0;

}

int string_ould(char str[])
{

    int k=0,h=0;
    while(str[k]!='\0')
    {
        if(str[k]=='o'&&str[k+1]=='u'&&str[k+2]=='l'&&str[k+3]=='d')
            h=1;
        k++;
    }
    return h;

}

**4 **
WITH FILE

#include<stdio.h>

#include<stdlib.h>

int main()
{
    
FILE *fp1,*fp2;

    int k=0,l=0,i=0,m,q;
    char str[10][1000],temp[1000];
    fp1=fopen("lines1.txt","r");
    fp2=fopen("line.txt","w");
    if(fp1==NULL)
    {
        
      printf("File does not exist.\n");
        exit(0);
    }

    printf("The lines containing the pattern 'ould' are\n");


    fputs("The lines containing the pattern 'ould' are\n",fp2);

    while(!feof(fp1))
    {

       fgets(str[i],1000,fp1);
       q=0;
       while(str[i][q]!='\0')
      

 {

           if(str[i][q]=='o'&&str[i][q+1]=='u'&&str[i][q+2]=='l'&&str[i][q+3]=='d')
           {
              puts(str[i]);
              fputs(str[i],fp2);
              l++;
           }
            q++;
       }
    }

    if(l==0)

 {

        printf("ZERO.There are no lines with 'ould' pattern\n");

        fputs("ZERO.There are no lines with 'ould' pattern\n",fp2);
    }

    fclose(fp1);

    fclose(fp2);
    return 0;


    }
