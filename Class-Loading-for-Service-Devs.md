las2peer allows to run multiple services using different library versions each. This allows dynamic service plugging and unplugging in future. To make use of this feature, service devs have to regard a few points.


## Library management in las2peer

las2peer differs between two types of libraries: Platform libraries (Java, las2peer Core, WebConnector, REST-Mapper and dependencies) and service bundles. A service bundle manages classes and dependencies of one service.

To make service bundles 100% compatible with the core, classes are first loaded from the platform libraries (contained in the `lib` folder). If this fails, las2peer loads classes from a Repository (which is currently a file system repository using the `service` folder). The service dev should place all service packages and dependencies in the Repository.

Service classes are always overridden by the Platform. As consequence, make sure that no service class is contained in the platform's classpath as this will bypass las2peer's class loading mechanism.


## Maintaining the file system repository

All service dependencies which are not contained in the core should be places into the "service" folder following this naming scheme:

`libraryName-major.minor.sub-build`

Services should follow the scheme

`service.package-major.minor.sub-build`

Where minor, sub and build are optional.


## Defining dependencies

las2peer automatically resolves the service's dependencies and resolves them. To make use of this mechanism, you need to define these dependencies in your jar-File.

*A convenient way for using this feature is WIP.*


## Checklist

* Always put your service jars in the `service` folder.

Dependency management (Debug):

* For debugging purposes, you can place your libraries and service jars in the `lib` folder. This will bypass las2peer's class loading.
* In order to start a service, the service jar needs also be located in the `service` folder.

Dependency management (Production):

* Place all dependencies that are not part of the las2peer platform into the `service` folder.
* Make sure that these dependencies are not contained in the `lib` folder.
* Add dependency information to your service jar.
