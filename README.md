# Microblog

Microblog is a small web application built with Python, Flask, and SQLAlchemy. Users can create an account, sign in, and sign out. The home page requires users to sign in and currently displays sample posts. Account information is saved in a database, with passwords stored as hashes.

## Local Setup

Run these commands from the project directory. On macOS or Linux, create and activate a virtual environment, then install the dependencies.

```bash
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
```

Apply the database migrations and start the development server.

```bash
python -m flask --app microblog db upgrade
python -m flask --app microblog run --debug
```

Open [http://127.0.0.1:5000/](http://127.0.0.1:5000/) in your browser. Select the registration link on the sign-in page to create an account, then sign in to view the home page.

## Project Structure

| File or directory | Purpose |
| --- | --- |
| `microblog.py` | The entry point Flask loads when you run the app. |
| `config.py` | Defines application settings, including the secret key and database connection. |
| `app/__init__.py` | Creates the Flask app and initializes SQLAlchemy, Flask-Migrate, and Flask-Login. |
| `app/routes.py` | Connects URLs such as `/login` and `/register` to Python functions that handle requests. |
| `app/forms.py` | Defines the sign-in and registration fields and validates submitted data. |
| `app/models.py` | Defines the `User` and `Post` database models and the methods for hashing and checking passwords. |
| `app/templates/base.html` | Provides the shared page layout, navigation, and flash messages. |
| `app/templates/index.html` | Displays the home page and its sample posts. |
| `app/templates/login.html` | Renders the sign-in form. |
| `app/templates/register.html` | Renders the registration form and displays validation errors. |
| `migrations/` | Tracks database schema changes so a fresh checkout can create the tables with `flask db upgrade`. |
| `requirements.txt` | Lists the Python dependencies needed to run the project. |

For example, when someone submits the registration form, `routes.py` receives the request and uses `forms.py` to validate the input. It then creates a `User` from `models.py`, hashes the password, saves the account to the database, and redirects the user to the sign-in page.

## Acknowledgments

Built while working through Chapter 5 of [Miguel Grinberg's Flask Mega-Tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world).