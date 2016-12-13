# FluentDB
### Fluent database interface for python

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
4. Have fun! 

#### Dependencies
1. [MySQL.connector](https://github.com/sanpingz/mysql-connector)

#### Example of use
```python
from lib.FluentDB.core import FluentDB


if __name__ == '__main__':
    # Instantiates FluentDB class and initiates the database driver 
    DB = FluentDB()
    
    # Executes "SELECT id, title FROM song WHERE title='Yellow' ORDER BY title ASC" query
    # and returns a mysql.connector cursor
    print(DB.table("song").select('id', 'title').where('title', 'Yellow').orderBy('title').get())
```

#### To do's
- [x] ~~Fetch data~~
- [ ] Insert data
- [ ] Update data
- [ ] Delete data
- [ ] Create table