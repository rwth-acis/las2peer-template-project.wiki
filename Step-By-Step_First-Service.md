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


#### 2. Adjusting the Service Name and Version

*Don't be irritated by all the errors that are shown to you be Eclipse, this is just because we have not fetched any libraries yet, so
you basically don't LAS2peer at this point yet;-)*  

We continue by changing the service name according to your desired choice.
Please open the 'service.properties' file ('etc' -> 'ant_configuration').
You now see five parameters, which you can adjust to your needs. (You could just leave everything as it is,
of course, then you will create a service called 'servicePackage' with its main class 'ServiceClass'.)
In this example, we changed the values to some alternative ones, just so you can see where else you have to adjust the
projects settings if you change those. The alternative values are:  

```
service.version=0.1
service.name=i5.las2peer.services.myNewService
service.path=i5/las2peer/services/myNewService
service.class=MyNewServiceMainClass
service.password=someNewPass
```  

Now, we have to adjust our project's structure accordingly. Therefore, please rename the two packages according to the value you gave
'service.name' (right-click on it -> Refactor -> Rename). A warning should pop up when you rename the second package, just continue there.  

Next, please change the name of the 'ServiceClass.java' file to the value you gave your 'service.class' (your service name).  

The following screenshot shows the renaming, left is the imported project and right the project with the names adjusted to the values above:  
![old and new project structure](assets/img/step-by-step_first-service/new-project-structure.png "old and new project structure")  
 
Your last step for adjusting the service name will be to open the 'ServiceTest.java' and change the line:  
`private static final String testServiceClass = "i5.las2peer.services.servicePackage.ServiceClass";` to  
`private static final String testServiceClass = "i5.las2peer.services.myNewService.MyNewServiceMainClass";`.  

#### 3. Fetching Dependencies
Now we have to fetch the actual LAS2peer (and some additional) libraries to start service development.  
Right-click on the 'build.xml' and select 'Run as -> Ant built...'.
A window should open and you should check (only) 'get_deps' according to the following screenshot:  
![fetching the libraries](assets/img/step-by-step_first-service/get-deps.png "fetching the libraries")  

You might need to refresh your view (right-click on project -> refresh) and all project errors should be gone now.
If not, Eclipse might have deleted some imports during your renaming process (since those could not have been resolved during this time).
Just go over each marked error and you should see some correction suggestion like "import this and that", which you can click and the error
should be gone.

#### 4. Going through the Code a Bit
Let's take a look at our main service class.





