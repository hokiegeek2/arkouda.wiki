# Arkouda Prometheus Exporter 

## Arkouda Generation of Exportable Metrics

Within the [MetricsMsg](https://github.com/hokiegeek2/arkouda/blob/monitoring/src/MetricsMsg.chpl) Chapel module is the following code required to generate and export metrics from Arkouda:

1. increment/decrement int metrics encapsulated with a Chapel Map
2. encapsulate metric data and metadata within a CounterMetric record
3. Export Arkouda metric data as a JSON blob generated from 1..n CounterMetric objects

The MetricsMsg module is integration into the Arkouda server-side workflow within the [arkouda_server](https://github.com/hokiegeek2/arkouda/blob/monitoring/src/arkouda_server.chpl) module.

## Python Prometheus Client for Arkouda

In the [monitoring](https://github.com/hokiegeek2/arkouda/tree/monitoring) there is a Python [monitoring](https://github.com/hokiegeek2/arkouda/blob/monitoring/arkouda/monitoring.py) module that contains a simple Arkouda Prometheus exporter. The Arkouda implementation is based upon an excellent [example](https://trstringer.com/quick-and-easy-prometheus-exporter/) developed and documented by [Thomas Stringer](https://trstringer.com/tabs/about/).