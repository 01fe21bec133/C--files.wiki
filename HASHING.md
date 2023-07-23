# Linear probe of hashing

#include <stdio.h>

#include <stdlib.h>

#include <string.h>


#define DICTIONARY_SIZE 100 // Number of slots in the hash table

#define WORD_MAX_LENGTH 50  // Maximum length of a word

// Structure to store a word in the dictionary

struct WordNode 

{
    
    char word[WORD_MAX_LENGTH];
    struct WordNode* next;

};

// Structure to represent the hash table

struct Dictionary 

{
    
 struct WordNode* hashTable[DICTIONARY_SIZE];

};

// Function to create a new WordNode

struct WordNode* createWordNode(const char* word)

 {
   
    struct WordNode* newNode = (struct WordNode*)malloc(sizeof(struct WordNode));
    strncpy(newNode->word, word, WORD_MAX_LENGTH);
    newNode->next = NULL;
    return newNode;
}

// Hash function to generate an index from a word
unsigned int hash(const char* word) 

{

    unsigned int hashValue = 0;
    int i;
    for ( i = 0; word[i] != '\0'; ++i) {
        hashValue = (hashValue * 31 + word[i]) % DICTIONARY_SIZE;
    }
    return hashValue;
}

// Function to insert a word into the dictionary

void insertWord(struct Dictionary* dictionary, const char* word) 

{

    unsigned int index = hash(word);
    struct WordNode* newNode = createWordNode(word);

    // If the slot is empty, add the new word directly
    if (dictionary->hashTable[index] == NULL) {
        dictionary->hashTable[index] = newNode;
    }
    // If there is a collision, use linear probing to find the next available slot
    else {
        while (dictionary->hashTable[index] != NULL) {
            index = (index + 1) % DICTIONARY_SIZE;
        }
        dictionary->hashTable[index] = newNode;
    }
}

// Function to check if a word is in the dictionary


int isWordInDictionary(struct Dictionary* dictionary, const char* word) 

{

    unsigned int index = hash(word);

    while (dictionary->hashTable[index] != NULL) {
        if (strcmp(dictionary->hashTable[index]->word, word) == 0) {
            return 1; // Word found in the dictionary
        }
        index = (index + 1) % DICTIONARY_SIZE;
    }

    return 0; // Word not found in the dictionary
}

// Function to free the memory used by the dictionary

void freeDictionary(struct Dictionary* dictionary)
 {

    int i;
    for ( i = 0; i < DICTIONARY_SIZE; ++i) {
        struct WordNode* current = dictionary->hashTable[i];
        while (current != NULL) {
            struct WordNode* temp = current;
            current = current->next;
            free(temp);
        }
    }
}

int main()
 {

    struct Dictionary dictionary;
    int i;
    for ( i = 0; i < DICTIONARY_SIZE; ++i) {
        dictionary.hashTable[i] = NULL;
    }

    // Example dictionary words (add more as needed)
    insertWord(&dictionary, "apple");
    insertWord(&dictionary, "banana");
    insertWord(&dictionary, "orange");
    insertWord(&dictionary, "grape");
    insertWord(&dictionary, "pear");

    char word[WORD_MAX_LENGTH];
    printf("Enter a word to check its spelling: ");
    scanf("%s", word);

    if (isWordInDictionary(&dictionary, word)) {
        printf("The word \"%s\" is spelled correctly!\n", word);
    } else {
        printf("The word \"%s\" is misspelled!\n", word);
    }

    freeDictionary(&dictionary);
    return 0;
}


# Quadratic hashing

#include <stdio.h>

#include <stdlib.h>

#include <string.h>

#define TABLE_SIZE 10

typedef struct

 {

    int key;
    char value[50];
} Record;

typedef struct

 {

   Record* table[TABLE_SIZE];
} HashTable;

int hash(int key) 

{

    return key % TABLE_SIZE;
}

int quadraticProbe(int key, int i)

 {

    return (hash(key) + i * i) % TABLE_SIZE;
}

void initializeTable(HashTable* ht) {
    int i;
    for ( i = 0; i < TABLE_SIZE; i++) {
        ht->table[i] = NULL;
    }
}

void insertRecord(HashTable* ht, Record* record) 

{

    int key = record->key;
    int index = hash(key);
    int i = 0;

    while (ht->table[index] != NULL) {
        i++;
        index = quadraticProbe(key, i);
    }

    ht->table[index] = record;
}

Record* searchRecord(HashTable* ht, int key)


 {

    int index = hash(key);
    int i = 0;

    while (ht->table[index] != NULL) {
        if (ht->table[index]->key == key) {
            return ht->table[index];
        }

        i++;
        index = quadraticProbe(key, i);
    }

    return NULL;
}

void deleteRecord(HashTable* ht, int key)
 
{

    int index = hash(key);
    int i = 0;

    while (ht->table[index] != NULL) {
        if (ht->table[index]->key == key) {
            free(ht->table[index]);
            ht->table[index] = NULL;
            return;
        }

        i++;
        index = quadraticProbe(key, i);
    }
}

int main()
 
{

    HashTable ht;
    initializeTable(&ht);

    int choice;
    do {
        printf("1. Insert record\n");
        printf("2. Search record\n");
        printf("3. Delete record\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: {
                Record* record = malloc(sizeof(Record));
                printf("Enter key: ");
                scanf("%d", &record->key);
                printf("Enter value: ");
                scanf("%s", record->value);
                insertRecord(&ht, record);
                break;
            }

            case 2: {
                int searchKey;
                printf("Enter key to search: ");
                scanf("%d", &searchKey);
                Record* result = searchRecord(&ht, searchKey);
                if (result != NULL) {
                    printf("Record found: Key = %d, Value = %s\n", result->key, result->value);
                } else {
                    printf("Record not found for key %d\n", searchKey);
                }
                break;
            }

            case 3: {
                int deleteKey;
                printf("Enter key to delete: ");
                scanf("%d", &deleteKey);
                deleteRecord(&ht, deleteKey);
                break;
            }

            case 4: {
                printf("Exiting...\n");
                break;
            }

            default:
                printf("Invalid choice. Please try again.\n");
        }

        printf("\n");
    } while (choice != 4);

    // Free allocated memory for records
    int i;
    for ( i = 0; i < TABLE_SIZE; i++) {
        if (ht.table[i] != NULL) {
            free(ht.table[i]);
        }
    }

    return 0;
}










































































































































































































































































































































































































