In .env file:
```
export FLASK_ENV=development
export FLASK_ENV_TEST=test
export DATABASE_URL="postgres://localhost/sportsmatch_api_db"
export JWT_SECRET_KEY=fredperry
export TEST_DATABASE_URL="postgres://localhost/sportsmatch_api_test_db"
```
Run commands 
```
$ pipenv install
$ pipenv shell
```
```
$ python manage.py db upgrade

$ python manage_test.py db upgrade
```
