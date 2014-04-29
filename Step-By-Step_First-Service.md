In this tutorial, you will learn the basics about LAS2peer service development. After this tutorial,
you will know the basics about LAS2peer service development and testing. We will not discuss how to
start a LAS2peer node via the L2pNodeLauncher tool to use it in a 'productive' environment. If you want
to learn about this, the [[tutorial on starting a LAS2peer network|Starting-A-LAS2peer-Network]]
is suggested. 


*Please make sure that you have installed the 'Strong Encryption Policy Files' before starting this tutorial
(see the project's ReadMe for additional information on this).  
Also, please note that this tutorial uses Windows 8 as OS and Eclipse as IDE. If you use another OS or IDE, some of the steps or screenshots
might slightly differ from your experience, but you still should be able to follow this tutorial.*  


#### 1. Project Checkout and Import

So let's begin. First, we have to checkout the template project from GitHub.
On the [main project's GitHub page](https://github.com/rwth-acis/LAS2peer-Template-Project),
on the right side you can find a "Download ZIP" button. Click this and extract the content to your chosen workspace.
(You can delete the '-master' extension from the folder name):  
![project main folder](assets/img/step-by-step_first-service/project-folder.png "project main folder")  

Now, open Eclipse and goto 'File->Import' and select 'General/Existing Projects into Workspace'.
A window opens and you should select your workspace as the root directory. You then check the 'LAS2pee-Template-Project' and click on finish:  
![import project](assets/img/step-by-step_first-service/import-project.png "import project")  


#### 2. Adjusting the Service Name

*Don't be irritated by all the errors that are shown to you be Eclipse, this is just because we have not fetched any libraries yet, so
you basically don't LAS2peer at this point yet;-)*  

We continue by changing the service name according to your desired choice. Please open the 'service.properties' file.
You now see five parameters, which you can adjust to your needs. (You could just leave everything as it is,
of course, then you will create a service called 'servicePackage' with its main class 'ServiceClass'.)
In this example, we changed the values to some alternative ones, just so you can see where else you have to adjust the
projects settings if you change those. The alternative values are:  
```
service.version=0.1
service.name=i5.las2peer.services.myNewService
service.path=i5/las2peer/services/myNewService
service.class=myNewServiceMainClass
service.password=someNewPass
```
