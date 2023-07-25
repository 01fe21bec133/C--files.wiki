# BFS of graphs

#include <stdio.h>

#include <stdlib.h>

#include <stdbool.h>

#define MAX_USERS 100

// Structure to represent a user in the social network
struct User

 {
    
    int id;
    char name[50];
    int friends[MAX_USERS];
    int numFriends;
};

// Function to add a friend to a user's friend list

void addFriend(struct User* user, int friendId) 

{
   
     if (user->numFriends < MAX_USERS) {
        user->friends[user->numFriends++] = friendId;
    }
}

// Function to perform BFS to find all friends of a given user

void findFriends(struct User users[], int numUsers, int userId)

 {
   
    int queue[MAX_USERS];
    bool visited[MAX_USERS] = {false};

    int front = 0;
    int rear = 0;

    // Enqueue the initial user
    queue[rear++] = userId;
    visited[userId] = true;

    printf("Friends of user '%s':\n", users[userId].name);

    while (front < rear) {
        int currentUserId = queue[front++];
        struct User* currentUser = &users[currentUserId];


      int i;
        for ( i = 0; i < currentUser->numFriends; i++) {
            int friendId = currentUser->friends[i];
            if (!visited[friendId]) {
                // Enqueue and mark the friend as visited
                queue[rear++] = friendId;
                visited[friendId] = true;

                printf("- %s\n", users[friendId].name);
            }
        }
    }
}


int main()

 {
    
    int numUsers;
    printf("Enter the number of users: ");
    scanf("%d", &numUsers);

    struct User users[MAX_USERS];

    // Input users' information

    int i,j;
    for ( i = 0; i < numUsers; i++) {
        printf("Enter the name of user %d: ", i);
        scanf("%s", users[i].name);
        users[i].id = i;
        users[i].numFriends = 0;

        int numFriends;
        printf("Enter the number of friends for user %d: ", i);
        scanf("%d", &numFriends);

        for ( j = 0; j < numFriends; j++) {
            int friendId;
            printf("Enter the friend ID for user %d (0 to %d): ", i, numUsers - 1);
            scanf("%d", &friendId);
            addFriend(&users[i], friendId);
        }
    }

    // Print all friends for each user using BFS

    for (i = 0; i < numUsers; i++) {
        findFriends(users, numUsers, i);
        printf("\n");
    }

    return 0;
}

# DFS of graphs

#include <stdio.h>

#include <stdlib.h>

#define MAX_NODES 100

// Structure to represent a node in the adjacency list
struct Node 

{
    
    int dest;
    struct Node* next;
};

// Structure to represent the adjacency list for each vertex
struct AdjList
 {
    
    struct Node* head;
};

// Structure to represent the graph
struct Graph
 {
    
    int numNodes;
    struct AdjList* array;
};

// Function to create a new graph with 'numNodes' vertices
struct Graph* createGraph(int numNodes) 
{
    
    struct Graph* graph = (struct Graph*)malloc(sizeof(struct Graph));
    graph->numNodes = numNodes;
    graph->array = (struct AdjList*)malloc(numNodes * sizeof(struct AdjList));

    int i;
    for ( i = 0; i < numNodes; ++i)
        graph->array[i].head = NULL;

    return graph;
}

// Function to add an edge between two vertices

void addEdge(struct Graph* graph, int src, int dest)

 {
   
    // Add an edge from src to dest
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->dest = dest;
    newNode->next = graph->array[src].head;
    graph->array[src].head = newNode;

    // Since the graph is undirected, add an edge from dest to src as well
    newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->dest = src;
    newNode->next = graph->array[dest].head;
    graph->array[dest].head = newNode;
}

// Recursive function to perform DFS

int isCyclicUtil(struct Graph* graph, int node, int parent, int visited[])

 {
   
     visited[node] = 1;

    // Traverse all adjacent vertices of the current node
    struct Node* current = graph->array[node].head;
    while (current != NULL) {
        int adjNode = current->dest;

        // If the adjacent vertex is not visited, recursively call isCyclicUtil
        if (!visited[adjNode]) {
            if (isCyclicUtil(graph, adjNode, node, visited))
                return 1;
        }
        // If the adjacent vertex is visited and not the parent of the current node, a cycle is found
        else if (adjNode != parent) {
            return 1;
        }

        current = current->next;
    }

    return 0;
}

// Function to detect cycles in the graph using DFS


int isCyclic(struct Graph* graph)

 {
   
    int visited[MAX_NODES] = {0};
    int i;

    for (i = 0; i < graph->numNodes; ++i) {
        if (!visited[i]) {
            if (isCyclicUtil(graph, i, -1, visited))
                return 1;
        }
    }

    return 0;
}

// Function to free the memory used by the graph


void freeGraph(struct Graph* graph)

 {

      int i;
      for ( i = 0; i < graph->numNodes; ++i) 
  
{
       
      struct Node* current = graph->array[i].head;
      while (current != NULL) {
            struct Node* temp = current;
            current = current->next;
            free(temp);
        }
    }
    free(graph->array);
    free(graph);
}

// Driver code to test the cycle detection using DFS

int main()

 {

    int numNodes, numEdges, src, dest;

    printf("Enter the number of nodes in the graph: ");
    scanf("%d", &numNodes);

    struct Graph* graph = createGraph(numNodes);

    printf("Enter the number of edges in the graph: ");
    scanf("%d", &numEdges);

    printf("Enter the edges (src dest) one by one:\n");

    int i;

    for ( i = 0; i < numEdges; ++i) {
        scanf("%d %d", &src, &dest);
        addEdge(graph, src, dest);
    }

    if (isCyclic(graph))
        printf("The graph contains a cycle.\n");
    else
        printf("The graph does not contain a cycle.\n");

    freeGraph(graph);
    return 0;
}
