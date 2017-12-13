### Configure Grafana for development

Grafana is available on [localhost:3000](http://localhost:3000). 

Login into Grafana with username `admin` and password `admin`

Click on [Add data source](http://localhost:3000/datasources/new?gettingstarted)

```
Name: Graphite
Type: Graphite
---
URL: http://localhost:7000
Access: direct
```

You can now create dashboards.


