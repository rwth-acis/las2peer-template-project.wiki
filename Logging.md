LAS2peer provides a global static logging class **i5.las2peer.logging.L2pLogger**. This logger extends the java.util.logging.Logger class and can be configured through it's interface. The actual static object is kept private to preserve inconsistent or unintended modifications. The L2pLogger class does not provide a constructor, but a factory method. It's recommended to instantiate a L2pLogger for each of your class by inserting the following code at the beginning of your class.

    private final L2pLogger logger = L2pLogger.getInstance(YourClassName.class.getName());

## Features
* By default the logger creates a log directory "./log/" and logs with log level FINEST to the default log file "**log/las2peer.log**".
* As mentioned the logger supports the Java native Log Levels. Please see [Level](http://docs.oracle.com/javase/8/docs/api/java/util/logging/Level.html).
* Log rotation is done. Currently it uses up to 10 files with max 1 MB each.
* Furthermore all logging output with INFO or higher is written to console (stderr). This way stdout is clean for developer defined output and the logging output may be filtered by system or external programs. Last but not least this is in compliance with the LAS2peer shell interactive mode.

## Monitoring
Special Events can be [logged](https://github.com/rwth-acis/LAS2peer-Monitoring-Data-Processing-Service) and later analysed with the [monitoring service](https://github.com/rwth-acis/LAS2peer-Monitoring-Data-Provision-Service). To publish a monitoring event please use the static **L2pLogger.logEvent(...)** methods. These special events are also written to the log file with log level FINER. This way they don't appear on the console with default levels. Since monitoring requires a LAS2peer context, it's only possible to log events from inside a L2pThread, which should be usually the case for a LAS2peer service.

## Customizing
A Node, Service or Connector may want to use it's own log file. Therefore it has to instantiate the L2pLogger and define a log file. To do so one just calls **setLogfilePrefix(String)** on its logger instance. The static L2pLogger instance still keeps logging to default file and console. This can be changed using **L2pLogger.setGlobalLogfilePrefix()** and **L2pLogger.setGlobalLogfileDirectory()** methods.
