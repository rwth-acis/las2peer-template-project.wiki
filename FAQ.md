Feel free to share your questions which came up using las2peer and help others with your solution.

* [Why does Ant get-deps not download the required dependencies?](#why-does-ant-get-deps-not-download-the-required-dependencies)
* [I started my service, why does the Webconnector not find my service methods?](#i-started-my-service-why-does-the-webconnector-not-find-my-service-methods)
* [Common mistakes](#common-mistakes)


## Why does Ant get-deps not download the required dependencies?
First of all check if you have the latest buildscript. Maybe the bundle argument is missing.
```xml
<target name="get_deps" depends="install-ivy" description="--> resolve dependencies">
        <ivy:retrieve type="jar, bundle"/>
</target>
```

## I started my service, why does the Webconnector not find my service methods?
Just wait a little bit. The Webconnector checks every 5 minutes for new service methods.
If it is still not working check your swagger annotations and your getRESTMapping.

## Common mistakes

### Java 8

las2peer is only compatible with Java 8. To check your Java version, run

    java -version

and make sure that the version number `1.8` appears somewhere in the output.
