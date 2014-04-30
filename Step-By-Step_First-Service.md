<<<<<<< HEAD
In this tutorial, you will learn the basics about LAS2peer service development. After this tutorial,
you will know the basics about LAS2peer service development and testing. It does not include information
on how to start a LAS2peer node via the L2pNodeLauncher tool to use it in a 'productive' environment.
If you want to (only) learn about this, the [[tutorial on starting a LAS2peer network|Starting-A-LAS2peer-Network]]
is suggested. Otherwise, we recommend this tutorial as your starting point into LAS2peer service development.  

*Please make sure that you have installed the 'Strong Encryption Policy Files' before starting this tutorial
(see the project's ReadMe for additional information on this).  
Also, please note that this tutorial uses Windows 8 as OS and Eclipse as IDE. If you use another OS or IDE, some of the steps or screenshots
might slightly differ from your experience, but you still should be able to follow this tutorial.*  


#### 1. Project Checkout and Import

So let's begin. First, we have to checkout the template project from GitHub.
On the [project's main GitHub page](https://github.com/rwth-acis/LAS2peer-Template-Project),
on the right side you can find a "Download ZIP" button. Click this and extract the content to your chosen workspace.
(You can delete the '-master' extension from the folder name):  
![project main folder](assets/img/step-by-step_first-service/project-folder.png "project main folder")  

Now, open Eclipse and goto 'File->Import' and select 'General/Existing Projects into Workspace'.
A window opens and you should select your workspace as the root directory. You then check the 'LAS2pee-Template-Project' and click on finish:  
![import project](assets/img/step-by-step_first-service/import-project.png "import project")  


#### 2. Adjusting the Service Name and Version

*Don't be irritated by all the errors that are shown to you be Eclipse, this is just because we have not fetched any libraries yet, so
you basically don't have LAS2peer at this point yet;-)*  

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
If not, Eclipse might have deleted some imports during your renaming process (since those could not be resolved during that time).
Just go over each marked error and you should see some correction suggestion like 'import some.class', which you can click and the error
should be gone.  


#### 4. Going through the Code

*Remark: We will not discuss all the details of a RESTful Web Service here. We just give you the minimal knowledge needed
to run your first service. There exists an [additional tutorial](https://github.com/rwth-acis/LAS2peer-WebConnector/wiki/home)
that covers RESTful development with LAS2peer in more detail, but it is recommended that you first gain a bit of knowledge of
how RESTful architectures look like before you start with it, since it focuses more on the technical part.*  
 

##### The Service Class

Let's take a look at our main service class ('MyNewServiceMainClass.java' in our example). It starts with the package declaration and
then there are some imports. Nothing fancy here, just plain old Java stuff. So next comes the class definition.  

You might notice two annotations, '@Path' and '@Version'. While the latter should be clear by itself (hint: If you changed the version
in your 'service.properties' file, guess what you should do here;-)), the first one might be not so intuitive. With this argument,
we explain the 'Web-Connector' (or more specific, the 'RESTMapper', but this is not important at the moment) on which path our service
can be reached via the HTTP / HTTPS protocol. A LAS2peer 'Connector' realizes the communication from a LAS2peer node to the outside.
So the Web-Connector is the Connector implementation used for RESTful access via HTTP/HTTPS. In our example we use the path 'example'.  

Let's take a look at the classes' content. It contains three methods. The first one 'getRestMapping' is needed again for the RESTful
access via the Web-Connector and you should just leave it as it is (since it is the same for every service).  
The next method is called 'validateLogin()'. Notice the '@GET' annotation and again the '@Path'. This means, that the method can be reached
via the HTTP 'GET' under the path 'example/validate' (main class path and then the path of the individual method).  

So what does it do? It creates a String and returns it. Ok, that's clear. The new part is here:  
	```((UserAgent) getActiveAgent()).getLoginName()```  
While it might be somehow clear what the result of this might be, let's shortly try to understand what exactly is happening.
In LAS2peer, every acting entity is an agent. So a user that calls a services' method is also an agent. So we tell the service to get the
'active' (=calling) agent, then we cast it to a 'UserAgent' (since, as previously said, *all* acting entities are agents, so the caller
could also have been for example a 'ServiceAgent', which has no login name) to be able to get his login name.  

 The last method again has two annotations, '@Post' and '@Path'. The path contains a value in curly brackets. This value is used in the methods'
 declaration in the annotation '@PathParam("input")'. Here you can see one way of passing values to a LAS2peer service via HTTP / HTTPS. In this
 case, we can address the method via 'example/myMethodPath/' and then add the value we want to pass to it, so for example 'example/myMethodPath/aValue'.
 The method itself just returns a String telling you what you have passed.  
 
##### The Test Class
 
 Now that we understood how our service looks like, let us take a look at the 'ServiceTest.java' which uses JUnit to test our service.  
 
 Usually, LAS2peer a test cases tries to simulate a service call. This means that you need the following components setup before running your test:
 
 * a LAS2peer node
 * your service running at this node
 * a connector running at this node that supports your chosen communication method
 * a user agent that makes the service calls
 
These are the global variables declared at the beginning of our test class:

	* HTTP_ADDRESS
	* HTTP_PORT 
	* node
	* connector
	* logStream
	* testAgent
	* testPass
	* testServiceClass
	* mainPath  

The first two define the address and port on which the Web-Connector is started. Node and connector are self explaining and the
log stream is used to log all upcoming connector events and print them after a test case. The test agent is the user agent used for calling
the methods and is unlocked by a passphrase. The test service class is your service and the main path is the service path we defined at the
beginning of our main service class.  

Next, we got the startServer and shutdownServer methods. Since those are annotated with '@BeforeClass' / '@AfterClass', they are executed once
before the first test and after the last one. Their implementation is a pretty straight forward LAS2peer node setup / shutdown and will not
be discussed in detail here.  

Now we focus on the actual tests.
=======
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
On the [project's main GitHub page](https://github.com/rwth-acis/LAS2peer-Template-Project),
on the right side you can find a "Download ZIP" button. Click this and extract the content to your chosen workspace.
(You can delete the '-master' extension from the folder name):  
![project main folder](assets/img/step-by-step_first-service/project-folder.png "project main folder")  

Now, open Eclipse and goto 'File->Import' and select 'General/Existing Projects into Workspace'.
A window opens and you should select your workspace as the root directory. You then check the 'LAS2pee-Template-Project' and click on finish:  
![import project](assets/img/step-by-step_first-service/import-project.png "import project")  


#### 2. Adjusting the Service Name and Version

*Don't be irritated by all the errors that are shown to you be Eclipse, this is just because we have not fetched any libraries yet, so
you basically don't have LAS2peer at this point yet;-)*  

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
If not, Eclipse might have deleted some imports during your renaming process (since those could not be resolved during that time).
Just go over each marked error and you should see some correction suggestion like 'import some.class', which you can click and the error
should be gone.


#### 4. Going through the Code

*Remark: We will not discuss all the details of a RESTful Web Service here. We just give you the minimal knowledge needed
to run your first service. There exists an [additional tutorial](https://github.com/rwth-acis/LAS2peer-WebConnector/wiki/home)
that covers RESTful development with LAS2peer in more detail, but it is recommended that you first gain a bit of knowledge of
how RESTful architectures look like before you start with it, since it focuses more on the technical part.*
 

##### The Service Class

Let's take a look at our main service class ('MyNewServiceMainClass.java' in our example). It starts with the package declaration and
then there are some imports. Nothing fancy here, just plain old Java stuff. So next comes the class definition.  

You might notice two annotations, '@Path' and '@Version'. While the latter should be clear by itself (hint: If you changed the version
in your 'service.properties' file, guess what you should do here;-)), the first one might be not so intuitive. With this argument,
we explain the 'Web-Connector' (or more specific, the 'RESTMapper', but this is not important at the moment) on which path our service
can be reached via the HTTP / HTTPS protocol. A LAS2peer 'Connector' realizes the communication from a LAS2peer node to the outside.
So the Web-Connector is the Connector implementation used for RESTful access via HTTP/HTTPS. In our example we use the path 'example'.  

Let's take a look at the classes' content. It contains three methods. The first one 'getRestMapping' is needed again for the RESTful
access via the Web-Connector and you should just leave it as it is (since it is the same for every service).  
The next method is called 'validateLogin()'. Notice the '@GET' annotation and again the '@Path'. This means, that the method can be reached
via the HTTP 'GET' under the path 'example/validate' (main class path and then the path of the individual method).  

So what does it do? It creates a String and returns it. Ok, that's clear. The new part is here:  
	```((UserAgent) getActiveAgent()).getLoginName()```  
While it might be somehow clear what the result of this might be, let's shortly try to understand what exactly is happening.
In LAS2peer, every acting entity is an agent. So a user that calls a services' method is also an agent. So we tell the service to get the
'active' (=calling) agent, then we cast it to a 'UserAgent' (since, as previously said, *all* acting entities are agents, so the caller
could also have been for example a 'ServiceAgent', which has no login name) to be able to get his login name.  

 The last method again has two annotations, '@Post' and '@Path'. The path contains a value in curly brackets. This value is used in the methods'
 declaration in the annotation '@PathParam("input")'. Here you can see one way of passing values to a LAS2peer service via HTTP / HTTPS. In this
 case, we can address the method via 'example/myMethodPath/' and then add the value we want to pass to it, so for example 'example/myMethodPath/aValue'.
 The method itself just returns a String telling you what you have passed.  
 
##### The Test Class
 
 Now that we understood how our service looks like, let us take a look at the 'ServiceTest.java' which uses JUnit to test our service.  
 
 To be Continued..
>>>>>>> refs/remotes/origin/master
