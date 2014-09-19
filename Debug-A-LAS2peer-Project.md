*This tutorial shortly explains how to use the Eclipse debug functionalities
to debug your LAS2peer services. We use the Ant build scripts that are provided
with the LAS2peer-Sample-Service project to debug into the unit tests. If you want
to execute your service on a running node directly, or use a modified build file,
the steps to be taken should be still similar, just adjust the target in the first
step accordingly.*

Debugging a LAS2peer application is simple! In just three steps, you can
debug your services like any other Java application developed with Eclipse.


#### 1. Modify your Build Script

First, you have to add the following two lines of code to the JUnit target
of your 'build.xml':

```
[..]
<junit fork="yes" haltonerror="yes" haltonfailure="yes" printsummary="yes">
    <jvmarg value="-Xdebug" />
    <jvmarg value="-Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=5432" />
    <classpath>
[..]
```

#### 2. Set Breakpoints and run your Tests
Toggle breakpoints in your service (or your test) code ('Run -> Toggle Breakpoint'
for example). Then execute your build script to run the JUnit-test target.


#### 3. Create and launch a Debug Configuration

In Eclipse, please click on "Run -> Debug Configurations" and add a new  'Remote Java
Configuration' in this window. Then, please add 'localhost' as host and '5432' as port
of the new configuration. Of course, you can also change the port by changing it here and
in the lines added in step one of this tutorial. Just make sure you choose a port that is
not currently occupied at your machine.

![New Remote Java Configuration](assets/img/debug_services.png "New Remote Java Configuration")  

Now you can launch your new configuration and at the first breakpoint, Eclipse should open the
debug perspective, where you can view your debug information. Please note that Eclipse saves
your new 'Remote Java Configuration', so the next time you want to debug your service, you can
just use the existing one for that.
