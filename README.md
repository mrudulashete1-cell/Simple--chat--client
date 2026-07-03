Simple Chat Client using Java

Project Description
This project is a simple chat application developed using Java Swing and Socket Programming. The application allows communication between a client and a server through a graphical user interface.

The project implements networking concepts such as socket connections, message transmission, connection management, and resource handling.

Features
- User-friendly GUI using Java Swing
- Send messages to server
- Receive messages from server
- Connect and Disconnect functionality
- Connection status display
- Proper socket and stream management
- Resource leak prevention
- Improved code structure and maintainability

Technologies Used
- Java
- Java Swing
- Socket Programming
- BufferedReader
- PrintWriter

Project Structure
Simple-Chat-Client/
├── ChatClient.java
├── ChatServer.java
├── README.md

How to Run
Step 1: Compile Java files
javac ChatServer.java
javac ChatClient.java

Step 2: Start Server
java ChatServer

Expected output:
Server starting...
Server started on port 5000
Waiting for client...

Step 3: Start Client
java ChatClient

Step 4: Test Chat
Enter sample messages:
Hello
Testing chat application
How are you?

Expected behavior:
- Client connects successfully
- Messages are sent and received
- Connection status updates correctly
- Resources close properly on disconnect

Improvements Implemented
- Removed hardcoded values using constants
- Added proper disconnect handling
- Closed socket and streams correctly
- Improved exception handling
- Increased code readability
- Followed better coding practices

Author
Project developed as part of Java Networking practice/project implementation.
