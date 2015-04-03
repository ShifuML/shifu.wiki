Two key features from Guagua 0.6.x.

### Zookeeper Dependency 
In Guagua 0.6.x, there are new Coordinators by default(NettyMasterCoordinator & NettyWorkerCoordinator). Worker results are not stored into zookeeper server. So zookeeper here is only used to store master results and coordination. We don't need a zookeeper with a big memory and disk. With that, embedded zookeeper server(in client or in master node) is enought for each model training Guagua job. User doesn't need to specify a zookeeper ensemble.

### Local Disk Support If no Enough Memory in Worker Process
Before Guagua 0.6.0, Guagua leverages memory to store training data and this is the key part to accelerate training progress. While in some big data case and in some clusters, no enough memory, user can store part into memory and others into local disk.
 