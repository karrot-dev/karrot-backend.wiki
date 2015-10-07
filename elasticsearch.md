## Handy plugins

Elasticsearch has a plugin mechanism to install useful tools for exploring data, etc... See https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-plugins.html or more info.

Some plugins from https://blog.codecentric.de/en/2014/03/elasticsearch-monitoring-and-management-plugins/:

Name    | Purpose                                        | Install name                | View URL
--------|------------------------------------------------|-----------------------------|------------------------
head    | helps you to explore the data inside es        | mobz/elasticsearch-head     | http://localhost:9200/_plugin/head/
kopf    | same kind of thing, a bit shinier/newer        | lmenezes/elasticsearch-kopf | http://localhost:9200/_plugin/kopf
HQ      | again, a bit the same                          | royrusso/elasticsearch-HQ   | http://localhost:9200/_plugin/HQ/




How you install them depends on your OS

### arch

```
sudo elasticsearch-plugin --install mobz/elasticsearch-head
```

### other

Might be one of:
```
plugin --install mobz/elasticsearch-head
/path/to/elasticsearch/bin/plugin --install mobz/elasticsearch-head
```