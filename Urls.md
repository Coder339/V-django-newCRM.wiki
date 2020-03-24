The `urlpatterns` list routes URLs to views. 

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
    path('business/',include('business_development.urls')),
    path('hr/',include('HR.urls')),
    path('payroll/',include('payroll.urls')),
    path('sla/',include('SLA.urls')),
    path('',home),
]                                   

  
### illustration of urls
`path('admin/', admin.site.urls),`  
    
- *routes to admin panel*

`path('accounts/',include('accounts.urls')),`
    
- *routes to accounts module*

`path('finance/',include('finance.urls')),`

- *routes to finance module*

`path('business/',include('business_development.urls')),`

- *routes to business developement module*

`path('hr/',include('HR.urls')),`

- *routes to HR module*

`path('payroll/',include('payroll.urls')),`

- *routes to payroll module*

`path('sla/',include('SLA.urls')),`

- *routes to SLA module*

`path('',home),`

- *routes to home web page*










    

   
 

   

 
    


   
   
       
