The `urlpatterns` list routes URLs to views and apis

[For more information please click here](https://docs.djangoproject.com/en/3.0/topics/http/urls/)

Examples:
- Function views
    1. Add an import:  from my_app import views
    2. Add a URL to urlpatterns:  path('', views.home, name='home')
- Class-based views
    1. Add an import:  from other_app.views import Home
    2. Add a URL to urlpatterns:  path('', Home.as_view(), name='home')
- Including another URLconf
    1. Import the include() function: from django.urls import include, path
    2. Add a URL to urlpatterns:  path('blog/', include('blog.urls'))

*URLS FOR CRM PROJECT*

  First some modules are imported from django library to add the functionality

  `from django.contrib import admin`

  `from django.urls import path,include`

  `from .views import home`
  
  *urlpatterns* = [

    path('admin/', admin.site.urls),
    path('accounts/',include('accounts.urls')),
    path('finance/',include('finance.urls')),
    path('project/',include('ProjectManagement.urls')),
    path('hr/',include('HR.urls')),
    path('payroll/',include('payroll.urls')),
    path('services/',include('services.urls')),
    path('sla/',include('SLA.urls')),
    path('',home),
]                                   

  
### illustration of urls
`path('admin/', admin.site.urls),`  
    
- *routes to admin panel*

   _if you type **http://127.0.0.1:8000/admin/** it will take you to the panel mentioned below_

   **Note:** your local server should be running by executing the command in terminal`python manage.py runserver`
  
   ![admin panel](http://i.xp.io/23eYSbrq.png)

`path('profile/',include('authentication.urls')),`
    
- *routes to authentication module*

  ![profiles](http://i.xp.io/23fhbcuM.png)

  
  after routing to the authentication module we have defined many urls again which routes to the another pages/panels
  
  ![auth-urls](http://i.xp.io/23fYDX0w.png)

  

**Same you can applied for other modules**  

`path('finance/',include('finance.urls')),`

- *routes to finance module*

`path('project/',include('ProjectManagement.urls')),`

- *routes to business developement module*

`path('hr/',include('HR.urls')),`

- *routes to HR module*

`path('payroll/',include('payroll.urls')),`

- *routes to payroll module*

`path('service/',include('services.urls')),`

- *routes to service module*

`path('sla/',include('SLA.urls')),`

- *routes to SLA module*

`path('',home),`

- *routes to home web page*













    

   
 

   

 
    


   
   
       
