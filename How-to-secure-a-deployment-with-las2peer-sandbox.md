Since release version 0.5.2 las2peer features a sandbox. The sandbox wraps the code executed on the local system and makes it possible to restrict some actions.

## Features

First of all the sandbox will block file access to system files and user data on the system. Most files inside a las2peer folder are readable to the (service-)code executed on the local node. In detail the file access can be configured in the etc/las2peer.policy file.

If your project doesn’t have a policy file, las2peer will automatically create a copy from the policy file shipped within las2peers jar on the first start.

Furthermore the sandbox can limit network access. This gives the node maintainer the option to restrict whether a port is used for las2peer or not. Especially a malicious service can’t block other system services like HTTP or IMAP, by opening those ports without permission.

Last but not least the security manager performs some checks to protect itself. First of with restriction to overwrite the security manager during runtime. Additionally file access to the policy file during runtime is blocked too. And finally changing the classpath e.g. adding further directories is not allowed during runtime.

## Enable sandboxing

To simplify developement, we decided to disable the sandbox by default. Nevertheless we strongly recommend to activate the sandbox for permanent deployments. To enable the sandbox please adapt the policy file (see below) and use the Junit test in src/test/java/i5/las2peer/security/SandboxTest.java to check it. If you experience issues while using the sandbox, please take a look at the log file and console output for blocked permissions.

To enable the sandbox comment out the following lines on top in the **etc/las2peer.policy** file:

`grant {`  
`permission java.security.AllPermission;`  
`};`