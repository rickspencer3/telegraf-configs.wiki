```
pi@raspberrypi:~/Downloads $ systemctl status telegraf
● telegraf.service - The plugin-driven server agent for reporting metrics into InfluxDB
   Loaded: loaded (/lib/systemd/system/telegraf.service; enabled; vendor preset: enabled)
   Active: active (running) since Mon 2019-12-16 10:07:43 EST; 18min ago
     Docs: https://github.com/influxdata/telegraf
 Main PID: 2284 (telegraf)
   CGroup: /system.slice/telegraf.service
           └─2284 /usr/bin/telegraf -config /etc/telegraf/telegraf.conf -config-directory /etc/telegraf/telegraf.d

Dec 16 10:25:30 raspberrypi telegraf[2284]: 2019-12-16T15:25:30Z D! [outputs.file] Buffer fullness: 0 / 10000 metrics
Dec 16 10:25:30 raspberrypi telegraf[2284]: 2019-12-16T15:25:30Z D! [outputs.influxdb_v2] Buffer fullness: 0 / 10000 metrics
Dec 16 10:25:40 raspberrypi telegraf[2284]: 2019-12-16T15:25:40Z D! [outputs.file] Buffer fullness: 0 / 10000 metrics
Dec 16 10:25:40 raspberrypi telegraf[2284]: 2019-12-16T15:25:40Z D! [outputs.influxdb_v2] Buffer fullness: 0 / 10000 metrics
Dec 16 10:25:50 raspberrypi telegraf[2284]: 2019-12-16T15:25:50Z D! [outputs.file] Buffer fullness: 0 / 10000 metrics
Dec 16 10:25:50 raspberrypi telegraf[2284]: 2019-12-16T15:25:50Z D! [outputs.influxdb_v2] Buffer fullness: 0 / 10000 metrics
Dec 16 10:26:00 raspberrypi telegraf[2284]: 2019-12-16T15:26:00Z D! [outputs.influxdb_v2] Buffer fullness: 0 / 10000 metrics
Dec 16 10:26:00 raspberrypi telegraf[2284]: 2019-12-16T15:26:00Z D! [outputs.file] Buffer fullness: 0 / 10000 metrics
Dec 16 10:26:10 raspberrypi telegraf[2284]: 2019-12-16T15:26:10Z D! [outputs.file] Buffer fullness: 0 / 10000 metrics
Dec 16 10:26:10 raspberrypi telegraf[2284]: 2019-12-16T15:26:10Z D! [outputs.influxdb_v2] Buffer fullness: 0 / 10000 metrics
```
