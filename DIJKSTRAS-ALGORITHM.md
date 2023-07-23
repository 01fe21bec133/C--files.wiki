
C code:
  
#include <stdio.h>

#include <stdbool.h>

#define INFINITY 9999

#define MAX_SIZE 100

void dijkstra(int graph[MAX_SIZE][MAX_SIZE], int source, int numVertices) 

{
    
    int distance[MAX_SIZE];
    bool visited[MAX_SIZE];
    int i, j, minDistance, nextNode;

    // Initialize distance and visited arrays
    for (i = 0; i < numVertices; i++) {
        distance[i] = INFINITY;
        visited[i] = false;
    }

    // Distance from source to itself is 0
    distance[source] = 0;

    for (i = 0; i < numVertices; i++) {
        // Find the node with the minimum distance
        minDistance = INFINITY;
        for (j = 0; j < numVertices; j++) {
            if (!visited[j] && distance[j] < minDistance) {
                minDistance = distance[j];
                nextNode = j;
            }
        }

        // Mark the selected node as visited
        visited[nextNode] = true;

        // Update the distance of adjacent nodes
        for (j = 0; j < numVertices; j++) {
            if (!visited[j] && graph[nextNode][j] != INFINITY) {
                int totalDistance = minDistance + graph[nextNode][j];
                if (totalDistance < distance[j]) {
                    distance[j] = totalDistance;
                }
            }
        }
    }

    // Print the shortest distances from the source
    printf("Shortest distances from source node %d:\n", source);
    for (i = 0; i < numVertices; i++) {
        printf("Node %d: Distance = %d\n", i, distance[i]);
    }
}

int main() 

{
    
    int numVertices, source, i, j;
    int graph[MAX_SIZE][MAX_SIZE];

    printf("Enter the number of vertices: ");
    scanf("%d", &numVertices);

    printf("Enter the adjacency matrix:\n");
    for (i = 0; i < numVertices; i++) {
        for (j = 0; j < numVertices; j++) {
            scanf("%d", &graph[i][j]);
            if (graph[i][j] == 0) {
                graph[i][j] = INFINITY;
            }
        }
    }

    printf("Enter the source node: ");
    scanf("%d", &source);

    dijkstra(graph, source, numVertices);

    return 0;
}
