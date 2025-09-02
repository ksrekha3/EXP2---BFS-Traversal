****# EXP2---BFS-Traversal**
**Name:**

**Register Number:**

**Aim:**
To Implement Breadth First Search Traversal of a Graph using Python 3.

Algorithm:
Construct a Graph with Nodes and Edges
Breadth First Search Uses Queue
Insert a START node to the Queue
Find its Successors Or neighbors and Check whether the node is visited or not
If Not Visited, add it to the Queue. Else Call The Function Again Until No more nodes needs to be visited.


**PROGRAM**

from collections import defaultdict
def bfs(graph, start, visited, path):
   
// Type your code

graph = defaultdict(list)
n, e = map(int, input("Enter number of nodes and edges (n e): ").split())
print("Enter edges (u v):")
for i in range(e):
    u, v = input().split()
    graph[u].append(v)
    graph[v].append(u)
print("Graph:", dict(graph))
start = 'A'
visited = defaultdict(bool)
path = []
traversed_path = dfs(graph, start, visited, path)
print("DFS Traversal Path:", traversed_path)


**Sample Input**
A B
A C
B D
B E
C E
D E

**Sample Output**
425817099-ec1ae02c-879c-4685-b4f5-44f51aab6596


**Result:**
Thus,a Graph was constructed and implementation of Depth First Search for the same graph was done successfully.
