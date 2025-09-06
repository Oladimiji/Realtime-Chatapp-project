# Real-Time Chat Application

This is a full-stack, real-time chat application built using *Django Channels*. It demonstrates the power of asynchronous programming in a traditional Django environment, allowing for instant, bidirectional communication between users in a chat room.

## Key Features

* *Real-Time Messaging: Implemented with **WebSockets* and an *ASGI server (Daphne)*, this feature allows messages to be sent and received instantly by all connected users.
* *Message History: All messages are stored in a **SQLite* database. When a user joins a chat room, the application retrieves and displays the chat history, providing a seamless experience.
* *User-Specific Chat Rooms*: Users can enter a room name and a unique username to join a specific conversation, with messages being sent only to the users in that particular room.
* *Online User Status*: The application tracks which users are connected to a specific chat room and displays their usernames in a real-time list.
* *Clean and Modular Architecture: The backend logic is separated into different components (consumers, **routing, and **models*), ensuring the application is easy to understand and extend.

## Technologies Used

* *Backend*: Python, Django, Django Channels, SQLite
* *Frontend*: JavaScript, HTML, CSS
* *Deployment*: ASGI (Asynchronous Server Gateway Interface)

## Getting Started

### Prerequisites

* Python 3.x
* pip (Python package installer)

### Installation

1.  *Clone the repository:*
    bash
    git clone [https://github.com/your-username/your-chatapp-project.git](https://github.com/your-username/your-chatapp-project.git)
    cd your-chatapp-project
    
2.  *Create a virtual environment:*
    bash
    python -m venv venv
    source venv/bin/activate   # On Windows: `venv\Scripts\activate`
    
3.  *Install dependencies:*
    bash
    pip install -r requirements.txt
    
4.  *Run database migrations:*
    bash
    python manage.py makemigrations
    python manage.py migrate
    

### Running the Application

This project requires two servers to run simultaneously: the standard Django development server and the ASGI server for WebSockets.

1.  *Start the Django development server* in a new terminal:
    bash
    python manage.py runserver
    
2.  *Start the ASGI server (Daphne)* in a separate terminal:
    bash
    daphne chatproject.asgi:application
    

The application will now be running. You can access it at http://127.0.0.1:8000/chat/.
