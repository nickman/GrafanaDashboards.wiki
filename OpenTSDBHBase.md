[OpenTSDB HBase](https://github.com/nickman/GrafanaDashboards/blob/master/dashboards/opentsdb/TSDBHBase.json)

## Description
Dashboard displays OpenTSDB internal HBase metrics.

## Tested With
* Grafana 1.9.1

## Target Data
The target metrics are maintained by OpenTSDB internally, but are not automatically converted to TSDB metrics. See the section titled **Self Monitoring** in the [OpenTSDB Quick Start](http://opentsdb.net/docs/build/html/user_guide/quickstart.html) for details on how to easilly feed these metrics back into an OpenTSDB instance. Other options include:
* [Bosun](http://bosun.org) automatically submits these metrics.
* See this [simple groovy script](https://github.com/nickman/GrafanaDashboards/blob/master/dashboards/opentsdb/TSDBStatsFeeder.groovy) that illustrates how this data can be fed.

## Templating

| Variable Name | Default Values | Notes |
| ------------- | ---------------------- | --------------------------------- |
| host | tpmint | That's my dev laptop. Replace with comma separated host names of all tracked OpenTSDB instances. |
| interval | 1m,10m,30m,1h,6h,12h,1d,7d,14d,30d | Grafana's **auto** interval works quite well. |
| rpctype | *, put, scan, increment, delete, get, rowLock, openScanner | |
| class | IncomingDataPoints, TsdbQuery, * | | 
| method | put, scan, put&#124;scan | | 
| ptile | 50, 75, 90, 95 | | 



## Screen Shot
![](https://github.com/nickman/GrafanaDashboards/blob/master/dashboards/opentsdb/TSDBHBase.png)