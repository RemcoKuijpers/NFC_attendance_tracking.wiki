# Database
## Introduction
A database is used for data that's displayed in the Gui, and for some variables that need to be remembered for opening the application the next time. The database engine that's used is [SQLite](https://www.sqlite.org/index.html). The [sqlite3](https://docs.python.org/3/library/sqlite3.html) module is used to interface the SQLite database with Python.
## DB Class
The DB python class that's in the file [Database.py](https://github.com/RemcoKuijpers/NFC_attendance_tracking/blob/master/Database.py) contains methods to get/write data to and from the database.