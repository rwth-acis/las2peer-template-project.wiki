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


