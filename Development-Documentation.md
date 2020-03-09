# Development documentation

## Platform:

For our project we use the Python 3.6.8 with Flask web framework.

We use the following Flask extensions:

1)Flask 0.12.2 for creating a web client

2)Flask-WTF 2.2.1 for creating HTML forms by using Python/Flask syntaxis

3)Flask-SQLAlchemy 2.4.1 for accessing the data base with Python sintaxis

4)Flask-Login 0.5.0 for managing logging

5)Flask-SocketIO 4.2.1 for creating the full-duplex communication over the TCP connection

6)PostgreSQL 11.7 for accessing the data base with the terminal(Not necessary)

7)psycopg2-binary 2.8.4 for accessing the data base via Python code

## Instruments:

### OS:

No specific requirement for the Operating system.

Recommended os is Linux Mint 19.3 Tricia (Ubuntu equivalent = Ubuntu Bionic 18.4)

### IDE:

We use Sublime Text for edit the Python/Flask code.

### DB:

We use PostgreSQL-client for local access the db via the terminal.

psycopg2-binary adapter to access the db with Python code.

### Browser:

No specific browser.

Recommended Firefox 64-bit for Linux Mint 1.0

## Version control and branching strategy:

### VCS:

We use git as a version control system for our project.

### Branching strategy:

We use the gitFlow branhcing strategy.
The master branch only has stable and working features in it.
Features are started in feature branches, when they are ready 
they are tested with everything else in the develop branch,
once that works its pushed to the master branch.
Quickfix branches only come out of the master branch, they are
used when something wasn't properly tested in the developer branch
and has to be fixed, work on feature branches is holted when a quickfix
is under way.

## Server address:

We have an Heroku account and a data base on their server.

### Heroku account:

username: Online Chess

pswd: OnlineChess!123

### DB URI:
    postgres://kcszumbnyngcpe:b6bff3fa03331de5fa50e583ab82b05524c0e1b1551fdc98673a56c558fbff29@ec2-35-168-54-239.compute-1.amazonaws.com:5432/d8ru7iuptl4q1i

## Setting up:

### Install all the packages:

1)pip3 install flask

2)pip3 install flask-WTF

3)pip3 install flask-sqlalchemy

4)pip3 install flask-login

5)pip3 install psycopg2-binary

6)pip3 install flask-socketio

### Building the project:

1)Run the following commands:

1.1.1)Windows:

> set FLASK_APP=hello

> flask run

1.1.2)UNIX:

`$ export FLASK_APP=hello`

`$ flask run`

1.2)OR:

1.2.1)Go to the application.py and change the:

`if __name__ == "__main__":`

	socketio.run(app)

TO:

`if __name__ == "__main__":`

	socketio.run(app, debug=True)

1.2.2)AND run the app with:

`python3 application.py`

2)Copy the link to the app and paste it in the browser.

## Official documentations:

1)Python - https://docs.python.org/3.6/

2)Flask - https://flask.palletsprojects.com/en/1.1.x/

3)Flask-WTF - https://flask-wtf.readthedocs.io/en/stable/

4)Flask-SQLAlchemy - https://flask-sqlalchemy.palletsprojects.com/en/2.x/

5)Flask-SocketIO - https://flask-socketio.readthedocs.io/en/latest/

6)Flask-Login - https://flask-login.readthedocs.io/en/latest/


## Other links:

https://www.youtube.com/playlist?list=PLlLKnYbrXi_rFrzsPa0NxZayHrT52a777