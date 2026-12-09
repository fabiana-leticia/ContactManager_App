# Contact Manager Application

## What is this?
This is a simple contact manager I built in Python. You can save People's names, phone numbers and emails. you can add, search, delete, and sort contacts. 


## What files are here:
- `hash_table.py` → where contacts are stored
- `contact.py` → what a contact looks like
- `contact_manager.py` → main program
- `sorting.py` → sorts contacts A-Z
- `test_collision.py` → checks collisions work
- `test.py` → compares how fast each sort is

  ## How to run it

  ### On Mac
  Open Terminal, go to your project folder and type:

 ```bash
python3 contact_manager.py
```

For the tests:

 ```bash
python3 test.py
python3 -m unittest test_collision.py
```

### On Windows
Open Command Prompt, go to your project folder and type:

```cmd
python contact_manager.py
```

For the tests:

```cmd
python test.py
python -m unittest test_collision.py
```

## More info
Check the Wiki in this repo for more details about how everything works.
