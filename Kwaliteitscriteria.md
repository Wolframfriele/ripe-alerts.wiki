# Kwaliteitscriteria

Hier volgen de algemene kwaliteitscriteria voor de applicatie, dit is een document dat wordt geüpdatet als er nieuwe informatie beschikbaar is. De criteria zijn onderverdeeld volgens de categorieen van het ISO 25010 model [1]. Momenteel is voor deze criteria nog geen test strategie, maar dit zouden we kunnen uitwerken.

**Functional Completeness**

Hier hebben we geen criteria, aangezien dit meer op de functionele criteria / acceptatie criteria zit en deze worden in de user stories beschreven.

**Performance Efficiency**

- Webpages of the user interface loads in less than 3 sec [2].
- Incoming measurements are analyzed in this is 400 seconds for PING measurements.
- Incoming measurements are analyzed in this is 900 seconds for traceroute measurements.
- The system needs to be able to monitor 10 measurements at the same time, on a 2-vCPU system with 4 GB Ram, 40GB disk space and 20TB network [3].

**Compatibility**

- Connections to the RIPE APIs are made through the back end (source Jeroen, still need to find an online source)

**Usability**

- Classes that can be implemented by users (plugins) are documented in the project wiki (source is an example) [12].
- The user interface follows the structure of RIPE atlas stat where possible, because users already are familliar with that lay-out.
  - Top of the screen is used for application title.
  - Main menu takes up the left side of the screen.
  - Main content takes up the remaining area.
    - Page title is shown inside the Main area at the top.

**Reliability**

- Connection with the streaming API is automaticly restored if the connection is lost.
- If the applictation goes offline the measurement data off the last day will be automaticly downloaded.

**Security**

- API endpoints require basic authentication [10].
- Password is stored as a hash [11].

**Maintainability**

- Python code passes pylint test (pep-8 compliant) [4].
- Back-end folder structure follows Django best practices [5].
- API endpoints are RESTful [6].
- Project has 60% test coverage [7].
- Front-end code follows the Vue style guide [8]
- Front-end code is linted by eslint [9].
- Git is structured according to trunk based development guides [13].

**Portability**

- Installing the application can be done by cloning from github, and running docker-compose build followed by docker-compose up.

# References

[1] International Organization For Standardization, &quot;Iso/Iec 25010,&quot; _Software Process: Improvement and Practice_, 2011.

[2] &quot;Average Page Load Times for 2020 - Are you faster? - MachMetrics Speed Blog.&quot; [https://www.machmetrics.com/speed-blog/average-page-load-times-for-2020/](https://www.machmetrics.com/speed-blog/average-page-load-times-for-2020/) (accessed Dec. 02, 2020).

[3] &quot;Truly thrifty cloud hosting - Hetzner Online GmbH.&quot; [https://www.hetzner.com/cloud](https://www.hetzner.com/cloud) (accessed Mar. 26, 2022).

[4] &quot;PEP 8 -- Style Guide for Python Code | [Python.org](http://Python.org/).&quot; [https://www.python.org/dev/peps/pep-0008/](https://www.python.org/dev/peps/pep-0008/) (accessed May 10, 2021).

[5] &quot;Best Practices for a Django Working Directory Structure | Delft Stack.&quot; [https://www.delftstack.com/howto/django/django-project-structure/](https://www.delftstack.com/howto/django/django-project-structure/) (accessed Mar. 26, 2022).

[6] &quot;Restful API - Restful API.&quot; [https://restfulapi.io/](https://restfulapi.io/) (accessed Mar. 26, 2022).

[7] &quot;Google Testing Blog: Code Coverage Best Practices.&quot; [https://testing.googleblog.com/2020/08/code-coverage-best-practices.html](https://testing.googleblog.com/2020/08/code-coverage-best-practices.html) (accessed Mar. 26, 2022).

[8] &quot;Style Guide — Vue.js.&quot; [https://vuejs.org/v2/style-guide/](https://vuejs.org/v2/style-guide/) (accessed Dec. 02, 2020).

[9] &quot;Introduction | eslint-plugin-vue.&quot; [https://eslint.vuejs.org/](https://eslint.vuejs.org/) (accessed Dec. 02, 2020).

[10] &quot;Authentication - Django REST framework.&quot; [https://www.django-rest-framework.org/api-guide/authentication/](https://www.django-rest-framework.org/api-guide/authentication/) (accessed Mar. 26, 2022).

[11] &quot;NIST Password Guidelines and Best Practices for 2020.&quot; [https://auth0.com/blog/dont-pass-on-the-new-nist-password-guidelines/](https://auth0.com/blog/dont-pass-on-the-new-nist-password-guidelines/) (accessed Mar. 26, 2022).

[12] &quot;Openplanet - Tutorial: Writing plugins.&quot; [https://openplanet.dev/docs/tutorials/writing-plugins](https://openplanet.dev/docs/tutorials/writing-plugins) (accessed Mar. 26, 2022).

[13] P. Hammant, &quot;Trunk Based Developent: Introduction.&quot; [https://trunkbaseddevelopment.com/](https://trunkbaseddevelopment.com/) (accessed Jan. 12, 2022).