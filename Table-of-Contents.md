## Running the site for local dev

#### How to run the frontend
1. Clone the project if you haven't already
1. Navigate to the project's directory, `/LifeLog`, and change directory to `/frontend`
1. Install the system requirements and build the project using the command `ng build` (what version of node should be used?)
1. Start the frontend using `ng serve`

#### How to run the backend 
1. Clone the project if you haven't already
1. Open up a virtual environment. Navigate to where your python virtual environment file is with the command `source ./activate` (your terminal prompt should look different, that lets you know you're in the vm)
1. Navigate to the project's directory, `/LifeLog`, and change directory to `/backend`
1. Install the system requirements using the command `pip install -r requirements.txt` (if you run into problems here, just recreate the virtual environment and then open it up)
1. Start the backend using the command `python manage.py runserver`