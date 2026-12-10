 Social Network Friend Suggestions Using BFS

 1. Project Description

Social Network Friend Suggestions is a Python-based application developed using a Graph data structure and the Breadth-First Search (BFS) algorithm. It helps users discover new friends based on their existing social connections.

Each user is represented as a vertex in the graph, and friendships are represented as edges. BFS is used to explore the network level by level and identify friends of friends. It also helps calculate the degrees of separation and find the shortest connection path between two users.

 2. Objectives

- To implement a Graph data structure using Python.
- To represent users and their friendships using an adjacency list.
- To suggest new friends using the BFS algorithm.
- To identify mutual friends between users.
- To calculate degrees of separation between two users.
- To find the shortest connection path in a social network.

 3. Technologies Used

- Programming Language: Python
- Platform: Google Colab
- Data Structure: Graph (Adjacency List)
- Algorithm: Breadth-First Search (BFS)
- Library: collections (deque)

 4. Features

1. Add User
2. Add Friendship
3. Remove Friendship
4. Display Social Network
5. Suggest Friends Using BFS
6. Find Degrees of Separation
7. Show Shortest Connection Path
8. Exit

 5. Data Structure and Algorithm Used

A Graph data structure is used to represent the social network.

Each user is represented as a vertex, and every friendship is represented as an undirected edge between two users.

The graph is implemented using an adjacency list.

The BFS algorithm uses:

- `queue` – stores users waiting to be visited.
- `visited` – keeps track of already visited users.
- `distance` – tracks the number of connections from the starting user.

BFS explores the network level by level:

- Level 0 – Selected user.
- Level 1 – Direct friends.
- Level 2 – Friends of friends.
- Level 3 – Friends at three connections away.

The application suggests users at Level 2 who are not already direct friends.

 6. How to Run

1. Open the project notebook in Google Colab.
2. Run the code cells in order.
3. Create users and establish friendships using the sample data or menu.
4. Select the friend suggestion option to find friends of friends.
5. Use the degrees of separation option to find the connection distance between two users.
6. Select the shortest connection path option to display the path between users.
7. Select the Exit option to stop the program.

 7. Testing

The project includes 8 test cases covering:

- Adding a new user.
- Adding a friendship between two users.
- Rejecting duplicate users.
- Handling friendships with unknown users.
- Suggesting friends of friends using BFS.
- Calculating degrees of separation.
- Removing an existing friendship.
- Handling users with no connection.

 8. Conclusion

This project demonstrates the practical implementation of a Graph data structure and the Breadth-First Search algorithm using Python. It helps identify friends of friends, find mutual connections, calculate degrees of separation, and determine the shortest path between users. It demonstrates how graph traversal algorithms can be used in real-world social networking applications.

 9. Author

Project: Social Network Friend Suggestions Using BFS  
Language: Python  
Data Structure: Graph (Adjacency List)  
Algorithm: Breadth-First Search (BFS)