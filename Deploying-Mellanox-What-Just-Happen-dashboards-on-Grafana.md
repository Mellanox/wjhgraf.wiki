1. Install Telegraf, InfluxDB, and Grafana
2. Use the following configuration [telegraf.conf](https://github.com/Mellanox/wjhgraf/blob/master/telegraf.conf) in: /etc/telegraf/telegraf.conf
3. Add Telegraf as datasource of Grafana if it isn't already added

![grafana_data_source image](https://github.com/Mellanox/wjhgraf/blob/master/grafana_data_source.png?raw=true)

4. Import Monitoring, Debug and L1 dashboards to grafana:
   * https://grafana.com/grafana/dashboards/11224
   * https://grafana.com/grafana/dashboards/11225
   * https://grafana.com/grafana/dashboards/11226


