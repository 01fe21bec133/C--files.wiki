# INORDER TRAVERSAL

#include <stdio.h>

#include <stdlib.h>

// Structure for a node of AVL tree

struct Node 

 {

    int key;
    struct Node *left;
    struct Node *right;
    int height;
};

// Function to get the height of a node

int getHeight(struct Node *node) 

{
   
     if (node == NULL)
        return 0;
    return node->height;
}

// Function to calculate the maximum of two integers

int max(int a, int b) 

{
    return (a > b) ? a : b;
}

// Function to create a new node with the given key
struct Node* newNode(int key) 

{
    
    struct Node* node = (struct Node*)malloc(sizeof(struct Node));
    node->key = key;
    node->left = NULL;
    node->right = NULL;
    node->height = 1;
    return node;
}

// Function to right rotate the subtree rooted with y

struct Node* rightRotate(struct Node* y)

 {
   
    struct Node* x = y->left;
    struct Node* T2 = x->right;

    // Perform rotation
    x->right = y;
    y->left = T2;

    // Update heights
    y->height = max(getHeight(y->left), getHeight(y->right)) + 1;
    x->height = max(getHeight(x->left), getHeight(x->right)) + 1;

    // Return the new root
    return x;
}

// Function to left rotate the subtree rooted with x

struct Node* leftRotate(struct Node* x)

 {
  
    struct Node* y = x->right;
    struct Node* T2 = y->left;

    // Perform rotation
    y->left = x;
    x->right = T2;

    // Update heights
    x->height = max(getHeight(x->left), getHeight(x->right)) + 1;
    y->height = max(getHeight(y->left), getHeight(y->right)) + 1;

    // Return the new root
    return y;
}

// Function to get the balance factor of a node

int getBalance(struct Node* node)

 {

    if (node == NULL)
        return 0;
    return getHeight(node->left) - getHeight(node->right);
}

// Function to insert a node into the AVL tree


struct Node* insert(struct Node* node, int key)

 {
    // Perform the normal BST insertion
    if (node == NULL)
        return newNode(key);

    if (key < node->key)
        node->left = insert(node->left, key);
    else if (key > node->key)
        node->right = insert(node->right, key);
    else // Equal keys are not allowed in BST
        return node;

    // Update the height of the ancestor node
    node->height = 1 + max(getHeight(node->left), getHeight(node->right));

    // Get the balance factor of this ancestor node to check for rotation
    int balance = getBalance(node);

    // Left Left Case
    if (balance > 1 && key < node->left->key)
        return rightRotate(node);

    // Right Right Case
    if (balance < -1 && key > node->right->key)
        return leftRotate(node);

    // Left Right Case
    if (balance > 1 && key > node->left->key) {
        node->left = leftRotate(node->left);
        return rightRotate(node);
    }

    // Right Left Case
    if (balance < -1 && key < node->right->key) {
        node->right = rightRotate(node->right);
        return leftRotate(node);
    }

    // Return the unchanged node pointer
    return node;
}

// Function to find the node with minimum key value

struct Node* minValueNode(struct Node* node) 

{

    struct Node* current = node;

    while (current->left != NULL)
        current = current->left;

    return current;
}

// Function to delete a node from the AVL tree

struct Node* deleteNode(struct Node* root, int key)

 {

    // Perform standard BST delete
    if (root == NULL)
        return root;

    if (key < root->key)
        root->left = deleteNode(root->left, key);

    else if (key > root->key)
        root->right = deleteNode(root->right, key);

    else {
        // Node with only one child or no child
        if ((root->left == NULL) || (root->right == NULL)) {
            struct Node* temp = root->left ? root->left : root->right;

            // No child case
            if (temp == NULL) {
                temp = root;
                root = NULL;
            } else // One child case
                *root = *temp;

            free(temp);
        } else {
            // Node with two children, get the inorder successor
            struct Node* temp = minValueNode(root->right);

            // Copy the inorder successor's data to this node
            root->key = temp->key;

            // Delete the inorder successor
            root->right = deleteNode(root->right, temp->key);
        }
    }

    // If the tree had only one node, then return
    if (root == NULL)
        return root;

    // Update the height of the current node
    root->height = 1 + max(getHeight(root->left), getHeight(root->right));

    // Get the balance factor of this node
    int balance = getBalance(root);

    // Left Left Case
    if (balance > 1 && getBalance(root->left) >= 0)
        return rightRotate(root);

    // Left Right Case
    if (balance > 1 && getBalance(root->left) < 0) {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }

    // Right Right Case
    if (balance < -1 && getBalance(root->right) <= 0)
        return leftRotate(root);

    // Right Left Case
    if (balance < -1 && getBalance(root->right) > 0) {
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }

    return root;
}

// Function to print the AVL tree in inorder traversal
void inorder(struct Node* root) 

{

    if (root != NULL) {
        inorder(root->left);
        printf("%d ", root->key);
        inorder(root->right);
    }
}

int main() 

{

    struct Node* root = NULL;
    int choice, key;

    while (1) {
        printf("\nAVL Tree Operations:\n");
        printf("1. Insert element\n");
        printf("2. Delete element\n");
        printf("3. Print tree in inorder traversal\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Enter the element to be inserted: ");
                scanf("%d", &key);
                root = insert(root, key);
                printf("Element %d inserted into the tree.\n", key);
                break;
            case 2:
                printf("Enter the element to be deleted: ");
                scanf("%d", &key);
                root = deleteNode(root, key);
                printf("Element %d deleted from the tree.\n", key);
                break;
            case 3:
                printf("AVL Tree (inorder traversal): ");
                inorder(root);
                printf("\n");
                break;
            case 4:
                printf("Exiting the program.\n");
                exit(0);
            default:
                printf("Invalid choice! Please enter a valid option.\n");
        }
    }

    return 0;
}

# PREORDER TRAVERSAL

#include <stdio.h>

#include <stdlib.h>

// Binary tree node structure


struct Node
 {

    int data;
    struct Node* left;
    struct Node* right;
};

// Function to create a new node

struct Node* createNode(int data)

 {

    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->left = newNode->right = NULL;
    return newNode;
}

// Function to perform preorder traversal and store the result in a file

void preorderTraversalToFile(struct Node* root, FILE* file) 

{

    if (root == NULL)
        return;

    // Store the current node's data in the file
    fprintf(file, "%d ", root->data);

    // Recursively traverse the left subtree
    preorderTraversalToFile(root->left, file);

    // Recursively traverse the right subtree
    preorderTraversalToFile(root->right, file);
}

int main()

 {

    // Create a binary tree
    struct Node* root = createNode(1);
    root->left = createNode(2);
    root->right = createNode(3);
    root->left->left = createNode(4);
    root->left->right = createNode(5);
    root->right->left = createNode(6);
    root->right->right = createNode(7);

    // Open the file for writing
    FILE* file = fopen("preorder.txt", "w");

    if (file == NULL) {
        printf("Failed to open the file.\n");
        return 1;
    }

    // Perform preorder traversal and store the result in the file
    preorderTraversalToFile(root, file);

    // Close the file
    fclose(file);

    printf("Preorder traversal has been stored in the file 'preorder.txt'.\n");

    return 0;
}


# POST ORDER TRAVERSAL

#include <stdio.h>


#include <stdlib.h>

// Binary tree node structure

struct Node

 {

    int data;
    struct Node* left;
    struct Node* right;
};

// Function to create a new node

struct Node* createNode(int data) 

{

    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->left = newNode->right = NULL;
    return newNode;
}

// Function to perform preorder traversal and store the result in a file

void preorderTraversalToFile(struct Node* root, FILE* file) 

{

    if (root == NULL)
        return;

    // Store the current node's data in the file
    fprintf(file, "%d ", root->data);

    // Recursively traverse the left subtree
    preorderTraversalToFile(root->left, file);

    // Recursively traverse the right subtree
    preorderTraversalToFile(root->right, file);
}

int main()

 {

    // Create a binary tree
    struct Node* root = createNode(1);
    root->left = createNode(2);
    root->right = createNode(3);
    root->left->left = createNode(4);
    root->left->right = createNode(5);
    root->right->left = createNode(6);
    root->right->right = createNode(7);

    // Open the file for writing
    FILE* file = fopen("preorder.txt", "w");

    if (file == NULL) {
        printf("Failed to open the file.\n");
        return 1;
    }

    // Perform preorder traversal and store the result in the file
    preorderTraversalToFile(root, file);

    // Close the file
    fclose(file);

    printf("Preorder traversal has been stored in the file 'preorder.txt'.\n");

    return 0;
}
