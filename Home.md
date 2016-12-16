# FluentDB
### Fluent database interface for python
This is an attempt to make database management with Python more fluid and intuitive. By wrapping the database modules within custom functions, we can standardize the different types of queries for a cleaner and easier workflow.

#### Limitations

- Python version:
    - Works with Python 3.x (tested with 3.5.2)
- Database drive:
    - The only driver available is [MySQL.connector](https://github.com/sanpingz/mysql-connector)
    - Implementation of abstract classes (still in the TODOs list) will make it easier to create new drivers for other database modules

#### Dependencies
These packages are required for FluentDB to work:

1. [Python 3.x](https://www.python.org/)
2. [MySQL.connector](https://github.com/sanpingz/mysql-connector)

#### Installation
1. Pull in the package
2. Create a `config.ini` file in the project's main folder
3. Add the following variables to the `config.ini` file:
```ini
[database]
driver=mysql
host={DB_HOST}
database={DB_DATABASE}
user={DB_USERNAME}
password={DB_PASSWORD}
```
Have fun! 

#### Vendor scripts
These packages are included out of the box. Check out the links for details on documentations:

1. [Python Inflector](https://github.com/ixmatus/inflector)

#### Example of use
```python
from lib.FluentDB.core import FluentDB


if __name__ == '__main__':
    # Instantiates FluentDB class and initiates the database driver 
    DB = FluentDB()
    
    # Executes "SELECT id, title FROM song WHERE title='Yellow' ORDER BY title ASC" query
    # and returns a list of SongModels or generic ModelBase.
    DB.table("song").select('id', 'title').where('title', 'Yellow').orderBy('title').get()
```

#### To do's
##### Coding fun
- [ ] Refactor MySQL Query Builder
- [ ] Create DB Drive interface
##### Docs
- [ ] Method doc blocks
- [ ] Models doc blocks
- [ ] Models docs
- [ ] Fetch data docs
- [ ] Insert data docs
- [ ] Update data docs
- [ ] Delete data docs
- [ ] Create table docs