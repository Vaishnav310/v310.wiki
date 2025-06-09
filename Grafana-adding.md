# Grafana adding in linux
### Ubuntu
```
sudo dpkg -i alloy-1.8.3-1.amd64.deb
```
### Redhat
```
rpm -i alloy-1.8.3-1.amd64.rpm
```

```
cd /etc/alloy/
```
```
 vi config.alloy
```
```
prometheus.exporter.unix "local_system" { }

prometheus.scrape "scrape_metrics" {
  targets         = prometheus.exporter.unix.local_system.targets
  forward_to      = [prometheus.relabel.filter_metrics.receiver]
  scrape_interval = "10s"
}

prometheus.relabel "filter_metrics" {
  rule {
    action        = "drop"
    source_labels = ["env"]
    regex         = "dev"
  }

  rule {
    action        = "replace"
    source_labels = ["host"]
    target_label  = "host"
    replacement   = "replacewithhostIP"
  }

  forward_to = [prometheus.remote_write.metrics_service.receiver]
}

prometheus.remote_write "metrics_service" {
    endpoint {
        url = "http://192.168.74.250:30909/api/v1/write"

        // basic_auth {
        //   username = "admin"
        //   password = "admin"
        // }
    }
}

```
```
sudo systemctl start alloy.service
```
```
sudo systemctl enable alloy.service
```
```
sudo systemctl status alloy.service
```


