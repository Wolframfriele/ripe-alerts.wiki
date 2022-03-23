## Intro
It's important to stay consistent in order to prevent unstructured or hard-to-maintain code.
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
As you can see, the projectroot and the project name is same. This is based of the usual Django workflow, i.e. the file output when creating a default Django project.

Next is our Style Guide, for this project we follow the [PEP8 guidelines](https://www.python.org/dev/peps/pep-0008/).
## Style Guide

| Type         | Name               | 
|--------------|--------------------| 
| Packages     | ``` lowercase ```  | 
| Modules      | ``` lowercase ```  |
| Classes      | ``` PascalCase ``` |
| Variables    | ``` camelCase ```  |
| Functions    | ``` camelCase ```  |
| Method Names | ``` camelCase ```  |

Last but not least, in case you got lost and want to find a specific type of code or if you want to know what each folder resembles.
## Project Folder Summary
```
ripe-alerts
├───anomalydetection          <- Django Projectroot directory of 'anomalydetection'
│   ├───anomalydetection      <- Django main folder
│   └───simple_alert          <- 'alert' app
│       └───detection_methods <- A folder containing all different kinds of detection 
│                                method classes in order to find anomalies. 
│
├───backend                   <- Django Projectroot directory of 'backend'
│   ├───api                   <- 'Django-Ninja' app containing all endpoints of our API and the Swagger-UI
│   ├───backend               <- Django main folder
│   ├───database              <- 'database' app for storing data in the database tables.
│   ├───feedback              <- 'feedback' app for our feedback system
│   └───notifications         <- 'notifications' app for our notification platform         
│
├───data                      <- Folder used by Docker-PostgreSQL to save data in the database
│
└───frontend                  <- Projectroot directory of Vue.js
    ├───public                <- static assets 
    └───src                   <- source folder Vue.js
        ├───components        <- Vue.js components, think of HTML elements.
        ├───router            <- All url routes of the web server.
        ├───styles            <- Binding HTML classes (mostly css)
        └───views             <- All web pages can be found here.
```