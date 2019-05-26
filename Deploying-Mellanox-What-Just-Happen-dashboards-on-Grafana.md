1. Install Telegraf, InfluxDB, and Grafana
2. Use the following configuration [telegraf.conf](https://github.com/Mellanox/wjhgraf/blob/master/telegraf.conf) in: /etc/telegraf/telegraf.conf
3. Add Telegraf as datasource of Grafana if it isn't already added

![grafana_data_source image](https://github.com/Mellanox/wjhgraf/blob/master/grafana_data_source.png?raw=true)

4. Import both Monitoring and Debug dashboards to grafana:
   * https://grafana.com/dashboards/10247
   * https://grafana.com/dashboards/10248


