## Sensu handler
If you ran the install script, the handler should already be in its place (```/etc/sensu/extensions/handlers/notifu.rb```). Now it's time to set it up. Here's an example:

```json
{
  "notifu": {
    "host": "localhost",
    "port": 6379,
    "db": 3
  }
}
```
Place that into a file within ```/etc/sensu/conf.d/``` directory. This configuration corresponds to ```redis_queues``` parameter in ```/etc/notifu.yaml``` (see below).

## Notifu
Notifu's configuration directory lies within ```/etc/notifu```. All config files have their own examples.

## Checks

## ElasticSearch (optional)

