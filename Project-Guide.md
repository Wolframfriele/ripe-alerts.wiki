## Intro
It's important to stay consistent in order to prevent unstructured and hard-to-maintain code.
This means adding the right files to the right folder!
For a quickstart, read the project guide below!

Our project consist of three important folders. 

|      Folder:       | Framework: |
|:------------------:|-----------:|
|     `backend`      |     Django |
| `anomalydetection` |     Django |
|     `frontend`     |     Vue.js |

For now, we will focus solely on Django.

Both of our Django projects follow the same layout below. 

## Django Directory Layout
```
[projectname]/             <- Projectroot directory
├───[projectname]          <- Django 'main' folder
│   ├───__init__.py
│   ├───settings.py
│   ├───urls.py
│   └───wsgi.py
├───manage.py      
├───[app1]
└───[app2] # et cetera.
```
As you can see, the projectroot and the project name is same.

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