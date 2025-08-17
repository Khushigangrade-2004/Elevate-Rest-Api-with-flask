✅ Flask To-Do API App
📝 Project Description

This is a simple To-Do List REST API built using Flask (Python) and tested using the requests library. The app allows users to manage tasks with basic CRUD operations:

Create a new task

Read (view) all tasks

Update a task

Delete a task

All tasks are stored in an in-memory Python list — no database is used.

🧰 Technologies Used

Python 3.x

Flask (for the REST API)

requests (for sending HTTP requests from the client script)

📁 File Structure
main.py
Readme.md

▶️ How to Run This App
1. Install Dependencies
pip install flask requests

2. Start the Flask Server
python main.py


The server will start at http://127.0.0.1:5000/todos

3. Run the Client to Interact with the API

Open a new terminal (leave the server running) and run:

python client.py

🔁 API Functionality 
Method	Endpoint	Description
GET	/todos	Get all tasks
POST	/todos	Add a new task
PUT	/todos/<id>	Update an existing task
DELETE	/todos/<id>	Delete a task
🧪 Example Usage

Sample Task JSON used in requests:

{
  "title": "Buy groceries",
  "completed": false
}


Example output from client.py:
#list of task
GET: [{done": false,
        "id": 1,
        "task": "Learn Python"}
        {done": false,
        "id": 2,
        "task": "Build first REST API"}]
#add new task
POST:{
    "task" : "learn by doing - updated"
}
#update in id 1
PUT: {
    "done" : true,
    "task" : "Learn Python and Flask"
}
#delete id 3
DELETE: {
    "message": "Todo deleted successfully"
}
