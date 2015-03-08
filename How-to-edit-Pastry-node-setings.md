In order to edit Pastry node setings you have to create configuration file under one of the following paths:
* ./pastry.properties
* ./etc/pastry.properties
* ./config/pastry.properties
* ./properties/pastry.properties

Inside this config file you can specify the following parameters:
* pastStorageDiscSize = 52428800

This is the storage size used on your local hard drive to persist data from the network. The default value is 50 MB.
* pastMemoryCacheSize = 10485760

This is the cache size used from your local memory. If you want to speed up your node/network we suggest larger values here. The default value is about 10 MB.

* pastReplicas = 3

This is the number of copies created by the Pastry network for each stored object (Envelope). For very dynamic networks with frequently joins and leaves you may want to increase this value to ensure data persistency.