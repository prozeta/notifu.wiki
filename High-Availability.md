== Redis

There are plenty of tutorials around the web, on how to run that. Redis Cluster is still considered unstable so the majority of solutions are using master-slave replication and redis-sentinel for switchovers.

== Handler for Sensu

Just run more sensu-server processes on separate nodes

== Notifu Processor

Since it's just a sidekiq worker, you only need to keep the same main config file (`notifu.yaml`) and codebase and you're good to run that on as many nodes as you wish.

== Notifu Actors

The same rules as for processor apply for actors too! :)

== API

When it's done (;]), you can run that also on many nodes behind HAProxy or some other LB.