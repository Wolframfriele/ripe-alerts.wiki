## Intro
Our project consist of multiple technologies: 

|      Folder      | Framework |
|:----------------:|----------:|
|     'backend'      |    Django |
| anomalydetection |    Django |
|     frontend     |    Vue.js |

* backend Django
* anomaly detection 
* frontend
* database (not important for now)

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
As you can see, the projectroot and the project name is same. It's important we're consistent this project, 
because we got 2 Django projects. 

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