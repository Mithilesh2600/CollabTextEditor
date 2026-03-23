# Collaborative Text Editor

A real-time collaborative text editor built in Java that allows multiple users to edit documents simultaneously over a network connection. The application features live text synchronization, user typing indicators, and persistent document storage.

![App preview](output.png)

## 🌟 Features

- **Real-time Collaboration**: Multiple users can edit the same document simultaneously
- **Live Text Synchronization**: Changes are instantly synchronized across all connected clients
- **User Typing Indicators**: Visual feedback showing when other users are typing
- **Document Persistence**: Automatic saving and loading of documents
- **File Locking**: Prevents conflicts during document operations
- **User-friendly GUI**: Intuitive Swing-based interface
- **Client-Server Architecture**: Robust networking with automatic connection handling
- **Cross-platform Compatibility**: Works on any Java-supported platform

## 🛠️ Technology Stack

- **Programming Language**: Java 8+
- **Build Tool**: Apache Maven
- **GUI Framework**: Java Swing
- **Networking**: Java Socket Programming (TCP)
- **File Operations**: Java NIO
- **Concurrency**: Java Threading and Executors
- **Testing Framework**: JUnit 4.11

## 📁 Project Structure

```text
collab-editor/
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/
│   │           └── kareem/
│   │               └── collab/
│   │                   ├── App.java                    # Main application entry point
│   │                   ├── networking/
│   │                   │   ├── Server.java             # Server implementation
│   │                   │   ├── Client.java             # Client implementation
│   │                   │   └── ClientHandler.java      # Server-side client handling
│   │                   ├── ui/
│   │                   │   ├── Home.java               # Main menu interface
│   │                   │   ├── TextEditor.java         # Text editor interface
│   │                   │   └── Ui.java                 # UI controller
│   │                   └── utils/
│   │                       ├── DocumentManager.java    # Document persistence
│   │                       └── FileUtils.java          # File utilities
│   └── test/
│       └── java/
│           └── com/
│               └── kareem/
│                   └── collab/
│                       └── AppTest.java
├── pom.xml                                             # Maven configuration
└── README.md
```

## 🚀 How It Works

### Architecture Overview

The application follows a **client-server architecture** with the following components:

#### 1. **Server (`Server.java`)**

- Listens on port 8080 for incoming client connections
- Manages document state and persistence
- Coordinates message broadcasting between clients
- Handles graceful shutdown and resource cleanup

#### 2. **Client (`Client.java`)**

- Connects to the server via TCP socket
- Sends text updates and receives real-time changes
- Handles message encoding/decoding for network transmission
- Manages connection lifecycle

#### 3. **Client Handler (`ClientHandler.java`)**

- Server-side component managing individual client connections
- Processes incoming messages and broadcasts to other clients
- Maintains global document state
- Handles client join/leave events

#### 4. **Text Editor (`TextEditor.java`)**

- Swing-based GUI for text editing
- Real-time text synchronization with other clients
- User typing indicators and status updates
- Document change detection and network communication

#### 5. **Document Manager (`DocumentManager.java`)**

- Persistent storage of document content
- Thread-safe file operations
- Automatic document loading on server startup
- Cleanup on application shutdown

### Communication Protocol

The application uses a custom text-based protocol over TCP:

- **TEXT Messages**: `TEXT|username|isTyping|encodedContent`
- **Server Messages**: `SERVER:` prefix for system notifications
- **Message Encoding**: Special characters are escaped for safe transmission

### Synchronization Flow

1. **User types in editor** → Document change detected
2. **Client sends update** → Message encoded and sent to server
3. **Server receives message** → Validates and updates global document state
4. **Server broadcasts** → Sends update to all other connected clients
5. **Clients receive update** → Decode message and update local editor
6. **Document saved** → Server persists changes to disk
