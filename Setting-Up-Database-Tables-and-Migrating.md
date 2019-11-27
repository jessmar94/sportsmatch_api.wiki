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
$ mkdir src/models
```

Create __init__ and PlayerModel model files:
```
$ touch src/models/PlayerModel.py
$ touch src/models/__init__.py
```

Create config file:
```
$ touch src/config.py
```

Add setup to config.py with database configurations:
```python
#src/config.py
import os

class Test(object):
    """
    Test environment configuration
    """
    TESTING = True
    JWT_SECRET_KEY = os.getenv('JWT_SECRET_KEY')
    SQLALCHEMY_DATABASE_URI = os.getenv('TEST_DATABASE_URL')

class Development(object):
    """
    Development environment configuration
    """
    DEBUG = True
    TESTING = False
    JWT_SECRET_KEY = os.getenv('JWT_SECRET_KEY')
    SQLALCHEMY_DATABASE_URI = os.getenv('DATABASE_URL')

class Production(object):
    """
    Production environment configurations
    """
    DEBUG = False
    TESTING = False
    SQLALCHEMY_DATABASE_URI = os.getenv('DATABASE_URL')
    JWT_SECRET_KEY = os.getenv('JWT_SECRET_KEY')

app_config = {
    'test': Test,
    'development': Development,
    'production': Production,
}
```
Create app.py in src folder:
```
$ touch src/app.py
```

Add the following configuration to the app file (app.py):
```python
#src/app.py
from flask import Flask
from .config import app_config
from .models import db, bcrypt # add this new line

def create_app(env_name):
  """
  Create app
  """
  
  # app initiliazation
  app = Flask(__name__)

  app.config.from_object(app_config[env_name])

  # initializing bcrypt
  bcrypt.init_app(app) # add this line

  db.init_app(app) # add this line

  @app.route('/', methods=['GET'])
  def index():
    """
    example endpoint
    """
    return 'Congratulations! Your first endpoint is workin'

  return app
```
Add setup for running app in command line to (run.py):
```python
#run.py
import os

from src.app import create_app

if __name__ == '__main__':
  env_name = os.getenv('FLASK_ENV')
  app = create_app(env_name)
  # run app
  app.run() 
```

Add database setup to model __init__.py (models/__init__.py):
```python
#src/models/__init__.py
from flask_sqlalchemy import SQLAlchemy
from flask_bcrypt import Bcrypt

# initialize our db
db = SQLAlchemy()
bcrypt = Bcrypt()
```

Create migration information for player (PlayerModel.py):
```python
#src/models/PlayerModel.py
class PlayerModel(db.Model): # PlayerModel class inherits from db.Model
  """
  Player Model
  """
  # name our table 'players'
  __tablename__ = 'players' 

  id = db.Column(db.Integer, primary_key=True)
  first_name = db.Column(db.String(60), nullable=False)
  last_name = db.Column(db.String(60), nullable=False)
  email = db.Column(db.String(128), unique=True, nullable=False)
  password = db.Column(db.String(128), nullable=False)
  gender = db.Column(db.String(50), nullable=False)
  ability = db.Column(db.String(50), nullable=False)
  dob = db.Column(db.Date, nullable=False)
  created_at = db.Column(db.DateTime)
  modified_at = db.Column(db.DateTime)
```

Create bcrypt methods for encrypting password (PlayerModel.py):
```python
#src/models/PlayerModel.py
  def __generate_hash(self, password):
    return bcrypt.generate_password_hash(password, rounds=10).decode("utf-8")

  def check_hash(self, password):
    return bcrypt.check_password_hash(self.password, password)
```
Create helper methods for PlayerModel.py (add to PlayerModel.py):
```python
#src/models/PlayerModel.py
def __init__(self, data):
    """
    Class constructor
    """
    self.first_name = data.get('first_name')
    self.last_name = data.get('last_name')
    self.email = data.get('email')
    self.password = self.__generate_hash(data.get('password'))
    self.gender = data.get('gender')
    self.ability = data.get('ability')
    self.dob = data.get('dob')
    self.created_at = datetime.datetime.utcnow()
    self.modified_at = datetime.datetime.utcnow()

  def save(self):
    db.session.add(self)
    db.session.commit()

  def update(self, data):
    for key, item in data.items():
      if key == 'password': # add this new line
        self.password = self.__generate_hash(value) # add this new line
      setattr(self, key, item)
    self.modified_at = datetime.datetime.utcnow()
    db.session.commit()

  def delete(self):
    db.session.delete(self)
    db.session.commit()

  @staticmethod
  def get_all_players():
    return PlayerModel.query.all()

  @staticmethod
  def get_one_player(id):
    return PlayerModel.query.get(id)

  def __repr(self):
    return '<id {}>'.format(self.id)
```

Create schema method for PlayerModel (add to PlayerModel.py), this uses the marshmallow pip and is for serializing and deserializing data as it is passed between the database and the API app:
```python
#src/models/PlayerModel.py
class PlayerSchema(Schema):
  """
  User Schema
  """
  id = fields.Int(dump_only=True)
  first_name = fields.Str(required=True)
  last_name = fields.Str(required=True)
  email = fields.Email(required=True)
  password = fields.Str(required=True)
  ability = fields.Str(required=True)
  gender = fields.Str(required=True)
  dob = fields.Date(required=True)
  created_at = fields.DateTime(dump_only=True)
  modified_at = fields.DateTime(dump_only=True)
  games = fields.Nested(GameSchema, many=True)
```
Create manage.py, manage_test.py and createdb.py in root folder:
```
$ touch manage.py
$ touch manage_test.py
$ touch createdb.py
```

Add the following code to the createdb.py file. This checks whether the databases are setup and creates them if not:
```python
#createdb.py
from sqlalchemy import create_engine
from sqlalchemy_utils import database_exists, create_database

def createdb(database_url):
    engine = create_engine(database_url)
    if not database_exists(engine.url):
        create_database(engine.url)

    print(database_exists(engine.url))

def createdb_test(database_url):
    engine = create_engine(database_url)
    if not database_exists(engine.url):
        create_database(engine.url)

    print(database_exists(engine.url))
```
Add the following to the manage.py. This is the creation of a script which exposes the migration commands to be run be run in the command line for using sqlalchemy. [See flask-script section of sqlalchemy](https://flask-migrate.readthedocs.io/en/latest/):
```python
#manage.py
import os
from flask_script import Manager
from flask_migrate import Migrate, MigrateCommand
from createdb import createdb
from dotenv import load_dotenv
load_dotenv()

from src.app import create_app, db

createdb(os.getenv('DATABASE_URL'))

env_name = os.getenv('FLASK_ENV')
app = create_app(env_name)

migrate = Migrate(app=app, db=db)

manager = Manager(app=app)

manager.add_command('db', MigrateCommand)

if __name__ == '__main__':
  manager.run()
```
Add the following to the manage_test.py. As above but for the testing database.
```python
#manage_test.py
import os
from flask_script import Manager
from flask_migrate import Migrate, MigrateCommand
from createdb import createdb_test
from dotenv import load_dotenv
load_dotenv()

from src.app import create_app, db

createdb_test(os.getenv('TEST_DATABASE_URL'))

env_name = os.getenv('FLASK_ENV_TEST')
app = create_app(env_name)

migrate = Migrate(app=app, db=db)

manager = Manager(app=app)

manager.add_command('db', MigrateCommand)

if __name__ == '__main__':
  manager.run()
```

Create database migrations, this command will search for changes that are required i.e. the PlayerModel and create a new migration for this. If no migrations have been run then it creates the migrations folder. When changes are made to the PlayerModel class or a new class is created then this can be run to create a new migration:
```
$ python manage.py db migrate
```

Run the database migrations, run both to apply the migrations to both databases:
```
$ python manage.py db upgrade
$ python manage_test.py db upgrade
```
