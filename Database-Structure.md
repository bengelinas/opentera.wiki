# Database Structure
An SQL database, supported [PostgreSQL](https://www.postgresql.org/), is at the core of the OpenTera platform. The database stores all the data and establish all the relationship between the different database objects in the system.

### Database objects
![OpenTera Database Objects](images/OpenTera_Objects.png)

### Database schema
The following image displays the current database schema.
![Database schema](https://github.com/introlab/opentera/blob/main/teraserver/docs/database/OpenTera.jpg)

## Objects models
OpenTera uses an object relational mapper (ORM) based on [SQLAlchemy](https://www.sqlalchemy.org/). Database upgrades are managed using [Alembic](https://alembic.sqlalchemy.org). 

Each of the database object has an [associated model](https://github.com/introlab/opentera/tree/main/teraserver/python/opentera/db/models), which defines the structure of the underlying database table and relationship, and also allows to directly manipulate those objects from the code without having to execute SQL queries directly from the code.

### Objects structure


### Base model

### Naming convention

## Database manager

### Access verification


