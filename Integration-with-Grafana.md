# Supported types

## Json Datasource
Source: https://grafana.com/grafana/plugins/simpod-json-datasource/

Json Datasource readsdata in 2 formats: **datapoints** and **table**


| HSM sensor type | Datapoints | Table  |
| :---            |    :---:   | :---:  |
| Boolean         | ✅        |   ✅   |
| Integer         | ✅        |   ✅   |
| Double          | ✅        |   ✅   |
| String          | ✅        |   ✅   |
| TimeSpan        | ✅        |   ✅   |
| IntegerBar      | ❌        |   ✅*  |
| DoubleBar       | ❌        |   ✅*  |
| File            | ❌        |   ❌   |