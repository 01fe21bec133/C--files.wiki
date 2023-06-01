#**1)  LINEAR QUEUE :**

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

**2)CIRCULAR QUEUE**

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
**4)PRIORITY QUEUE**

#include <stdio.h>

#include <stdlib.h>


typedef struct
 {
   
    int priority;
    int data;
} Node;

void enqueue(Node* queue, int* rear, int priority, int data)

 {
   
     int i;
    for (i = *rear - 1; i >= 0; i--) {
        if (priority >= queue[i].priority) {
            queue[i + 1].priority = priority;
            queue[i + 1].data = data;
            break;
        }
        queue[i + 1] = queue[i];
    }
    if (i == -1) {
        queue[0].priority = priority;
        queue[0].data = data;
    }
    (*rear)++;
}

void dequeue(Node* queue, int* rear) 

{
   
    if (*rear == 0) {
        printf("Priority Queue is empty.\n");
        return;
    }
    printf("Dequeued element: %d (Priority: %d)\n", queue[*rear - 1].data, queue[*rear - 1].priority);
    (*rear)--;
}

void displayQueue(Node* queue, int rear) 

{

    int i;
    if (rear == 0) {
        printf("Priority Queue is empty.\n");
        return;
    }
    printf("Priority Queue:\n");
    for ( i = rear - 1; i >= 0; i--) {
        printf("Element: %d (Priority: %d)\n", queue[i].data, queue[i].priority);
    }
}

void saveQueueToFile(Node* queue, int rear, const char* filename) 

{
   
     FILE* file = fopen(filename, "w");
    int i;
    if (file == NULL) {
        printf("Error opening file.\n");
        return;
    }
    for ( i = rear - 1; i >= 0; i--) {
        fprintf(file, "%d %d\n", queue[i].priority, queue[i].data);
    }
    fclose(file);
    printf("Priority Queue saved to file successfully.\n");
}

void loadQueueFromFile(Node* queue, int* rear, const char* filename) 

{
    
    FILE* file = fopen(filename, "r");
    if (file == NULL) {
        printf("Error opening file.\n");
        return;
    }
    int priority, data;
    while (fscanf(file, "%d %d", &priority, &data) != EOF) {
        enqueue(queue, rear, priority, data);
    }
    fclose(file);
    printf("Priority Queue loaded from file successfully.\n");
}

int main()
 {
    
    Node queue[100];
    int rear = 0;

    // Enqueue elements
    enqueue(queue, &rear, 3, 100);
    enqueue(queue, &rear, 1, 200);
    enqueue(queue, &rear, 2, 300);

    // Display the queue
    displayQueue(queue, rear);

    // Save the queue to a file
    saveQueueToFile(queue, rear, "queue.txt");

    // Dequeue an element
    dequeue(queue, &rear);

    // Load the queue from a file
    loadQueueFromFile(queue, &rear, "queue.txt");

    // Display the queue again
    displayQueue(queue, rear);

    return 0;
}

**5)DOUBLE ENDED QUEUE**


#include <stdlib.h>

struct Node

{
   
    int data;
    struct Node* next;
    struct Node* prev;
};

struct Deque 

{
   
    struct Node* front;
    struct Node* rear;
};

void initDeque(struct Deque* deque)

 {
   
    deque->front = NULL;
    deque->rear = NULL;
}

int isEmpty(struct Deque* deque)

 {
    
   return (deque->front == NULL);
}

void insertFront(struct Deque* deque, int data)

 {
    
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->next = deque->front;
    newNode->prev = NULL;

    if (isEmpty(deque)) {
        deque->front = newNode;
        deque->rear = newNode;
    } else {
        deque->front->prev = newNode;
        deque->front = newNode;
    }
}

void insertRear(struct Deque* deque, int data)

 {
    
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->next = NULL;
    newNode->prev = deque->rear;

    if (isEmpty(deque)) {
        deque->front = newNode;
        deque->rear = newNode;
    } else {
        deque->rear->next = newNode;
        deque->rear = newNode;
    }
}

int deleteFront(struct Deque* deque)

 {
    
       if (isEmpty(deque)) {
        printf("Deque is empty!\n");
        return -1;
    }

    struct Node* temp = deque->front;
    int data = temp->data;

    deque->front = deque->front->next;

    if (deque->front == NULL)
        deque->rear = NULL;
    else
        deque->front->prev = NULL;

    free(temp);
    return data;
}

int deleteRear(struct Deque* deque) 

{
   
       if (isEmpty(deque)) {
        printf("Deque is empty!\n");
        return -1;
    }

    struct Node* temp = deque->rear;
    int data = temp->data;

    deque->rear = deque->rear->prev;

    if (deque->rear == NULL)
        deque->front = NULL;
    else
        deque->rear->next = NULL;

    free(temp);
    return data;
}

void printDeque(struct Deque* deque) 

{
   
       if (isEmpty(deque)) {
        printf("Deque is empty!\n");
        return;
    }

    struct Node* current = deque->front;
    while (current != NULL) {
        printf("%d ", current->data);
        current = current->next;
    }
    printf("\n");
}

void saveDequeToFile(struct Deque* deque, const char* filename)

 {
    
    FILE* file = fopen(filename, "w");
    if (file == NULL) {
        printf("Failed to open file!\n");
        return;
    }

    struct Node* current = deque->front;
    while (current != NULL) {
        fprintf(file, "%d ", current->data);
        current = current->next;
    }

    fclose(file);
}

void loadDequeFromFile(struct Deque* deque, const char* filename) 

{
   
    FILE* file = fopen(filename, "r");
    if (file == NULL) {
        printf("Failed to open file!\n");
        return;
    }

    int data;
    while (fscanf(file, "%d", &data) != EOF) {
        insertRear(deque, data);
    }

    fclose(file);
}

**6)STACK USING TOP=0**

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


