### Directory Layout
```
[projectname]/
│
├───[projectname]               # Tells Git which files to ignore in this GitHub repository
│   ├───__init__.py
│   ├───settings.py
│   ├───urls.py
│   ├───wsgi.py
├───manage.py       # A YAML file for running multi-container Docker applications
├───README.md                # A text containing information about the other files in this project
│ 
```
ss
## Style Guide
For this project we follow the [PEP8 guidelines](https://www.python.org/dev/peps/pep-0008/).

| Type         | Name               | 
|--------------|--------------------| 
| Packages     | ``` lowercase ```  | 
| Modules      | ``` lowercase ```  |
| Classes      | ``` PascalCase ``` |
| Variables    | ``` camelCase ```  |
| Functions    | ``` camelCase ```  |
| Method Names | ``` camelCase ```  |