Enter virtual environment:
```
$ pipenv shell
```

Added dependencies:
```
$ pipenv install flask-sqlalchemy flask-migrate flask-script sqlalchemy-utils python-dotenv marshmallow psycopg2-binary
``` 

Setup the .env file in the home directory and add the following:
```
export FLASK_ENV=development
export FLASK_ENV_TEST=test
export DATABASE_URL="postgres://localhost/sportsmatch_api_db"
export TEST_DATABASE_URL="postgres://localhost/sportsmatch_api_test_db"
```

Setup folder structure for models:
```
$ mkdir models
```

Create __init__ and PlayerModel model files:
```
$ touch models/PlayerModel.py
$ touch models/__init__.py
```

Run database migrations:
```
$ python manage.py db upgrade
$ python manage_test.py db upgrade
```

Run the app:
```
$ python run.py
```
