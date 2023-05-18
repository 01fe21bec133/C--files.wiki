1)  LINEAR QUEUE USING FILE:

#include<stdio.h>

#include<stdlib.h>

#define SIZE 30

struct queue
{
    int front,rear;
    int items[SIZE];

};

void createqueue(struct queue*Q)

{
    Q->front=0;
    Q->rear=-1;
}

int isEmpty(struct queue*Q)

{
    if(Q->front>Q->rear)
    return 1;
return 0;
}

int isFull(struct queue *Q)

{
    if(Q->rear==(SIZE-1))
        return 1;
        return 0;
}


void insert(struct queue*Q,int x)
{
    if(isFull(Q))

        printf("Queue is full\n");
    else
    {
        Q->rear++;

        Q->items[Q->rear]=x;
    }
}

int dlt(struct queue *Q)
{
    int x;
        x=Q->items[Q->front];
        Q->front++;
        return x;

}


void display(struct queue*Q)
{
     FILE *fp4 = fopen("queue.txt", "w");
    int i;
    for(i=Q->front;i<=Q->rear;i++)
        {
            printf("%d ",Q->items[i]);
            fprintf(fp4, "%d ", Q->items[i]);
        }
}

int main()
{
    struct queue Q;
    int x,n,ch;
    FILE* fp2 = fopen("insert.txt", "w");
    FILE* fp3 = fopen("dlt.txt", "w");
    createqueue(&Q);
    while(1)
    {
         printf("enter the choice\n");
         printf("\n1.Insert\n");
        printf("2.Delete\n");
        printf("3.Display\n");
        printf("4.Exit\n");
        scanf("%d",&ch);
        switch(ch)
        {
             case 1: printf("Enter element:");
                     scanf("%d",&x);
                     fprintf(fp2, "%d ", x);
                     insert(&Q,x);
                     break;
             case 2:if(isEmpty(&Q))
                  printf("queue empty\n");
                  else
                   {
                    n=dlt(&Q);
                    fprintf(fp3, "%d ", n);
                   // printf("%d\n",n);
                  }
                   break;
            case 3:display(&Q);
                   break;
            case 4:exit(0);

        }
    }
}
![Screenshot (71)](https://github.com/01fe21bec133/C--files/assets/131394040/f9799143-0346-4b49-a871-1801fc748b03)
![Screenshot (74)](https://github.com/01fe21bec133/C--files/assets/131394040/24c8ef64-5304-477a-ab14-cf2d0b827366)
![Screenshot (76)](https://github.com/01fe21bec133/C--files/assets/131394040/775c6bc6-e318-4859-8848-66fffe27c72b)


2) CIRCULAR QUEUE USING FILE

#include<stdio.h>

#include<stdlib.h>

#include<string.h>

#define size 3

struct queue
{
    int data[size];
    int front;
    int rear;
};

void create(struct queue *q)
{
    q->front=-1;
    q->rear=-1;
}
int isEmpty(struct queue *q)
{
    if(q->rear==-1)
    {
        return 1;
    }
    return 0;
}


void enqueue(struct queue *q,int e)
{
    if((q->rear+1)%size==q->front)
    {
        printf("queue is full");
    }
    else if(q->front==-1)
        q->front++;
        q->rear=(q->rear+1)%size;
        q->data[q->rear]=e;
        printf("\n%d",q->data[q->rear]);
}


int dequeue(struct queue *q)
{
    int ele;
    if(q->rear==-1)
    {
        printf("queue is empty");
    }

    else
    {
        ele=q->data[q->front];
        if(q->front==q->rear)
        {
            q->front=-1;
            q->rear=-1;
        }
        else
        {
            q->front=(q->front+1)%size;
        }
        return ele;
       // printf("\n deleted elements=%d\n",ele);
    }
}


void display(struct queue *q)
{
    int i;
    for(i=q->front;i!=q->rear;i=(i+1)%size)
    {
        printf("%d\n",q->data[i]);
    }
    printf("%d",q->data[i]);
}


int main()
{
    struct queue *q,q1;
    q=&q1;
    int ch,e,a,E;
    FILE* fp2 = fopen("enqueue.txt", "w");
    FILE* fp3 = fopen("dequeue.txt", "w");
    create(q);
    while(1)
    {
        printf("\n1. insert\n2.delete\n3.display\n4.exit");
        printf("enter the choice\n");
        scanf("%d",&ch);
        switch(ch)
        {
            case 1:printf("enter the data\n");
                    scanf("%d",&e);
                    fprintf(fp2, "%d ", e);
                    enqueue(q,e);
                    break;
            case 2:E=dequeue(q);
                   fprintf(fp3, "%d ", E);
                   break;

            case 3:display(q);
                  break;

            case 4:exit(0);
        }
    }
}

3) STACK USING TOP=0 ( USING FILE)

#include<stdio.h>

#include<stdlib.h>

#define SIZE 30

struct queue
{
    int front,rear;
    int items[SIZE];
};
void createqueue(struct queue*Q)
{
    Q->front=0;
    Q->rear=-1;
}

int isEmpty(struct queue*Q)
{
    if(Q->front>Q->rear)
        return 1;
    return 0;
}
int isFull(struct queue *Q)
{
    if(Q->rear==(SIZE-1))
        return 1;
    return 0;
}

void insert(struct queue*Q,int x)
{
    if(isFull(Q))
        printf("Queue is full\n");
    else
    {
        Q->rear++;
        Q->items[Q->rear]=x;
    }
}

int dlt(struct queue *Q)
{
    int x;
        x=Q->items[Q->front];
        Q->front++;
        return x;

}
void display(struct queue*Q)
{
     FILE *fp4 = fopen("queue.txt", "w");
    int i;
    for(i=Q->front;i<=Q->rear;i++)
        {
            printf("%d ",Q->items[i]);
            fprintf(fp4, "%d ", Q->items[i]);
        }
}

int main()
{
    struct queue Q;
    int x,n,ch;
    FILE* fp2 = fopen("insert.txt", "w");
    FILE* fp3 = fopen("dlt.txt", "w");
    createqueue(&Q);

    while(1)
    {
         printf("enter the choice\n");
         printf("\n1.Insert\n");
        printf("2.Delete\n");
        printf("3.Display\n");
        printf("4.Exit\n");
        scanf("%d",&ch);
        switch(ch)
        {
             case 1: printf("Enter element:");
                     scanf("%d",&x);
                     fprintf(fp2, "%d ", x);
                     insert(&Q,x);
                     break;
             case 2:if(isEmpty(&Q))
                  printf("queue empty\n");
                  else
                   {
                    n=dlt(&Q);
                    fprintf(fp3, "%d ", n);
                   // printf("%d\n",n);
                  }
                   break;
            case 3:display(&Q);
                   break;
            case 4:exit(0);

        }
    }
}


