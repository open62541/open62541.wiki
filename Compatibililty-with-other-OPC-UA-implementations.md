All data is valid for 0.2 branch

## Client connecting to open62541-server

| Client  | Read, Write, Browse | Subscriptions | Notes
| ------------- | ------------- | ------------- |--------- |
| UaExpert  | yes  | yes
| Siemens OPC Scout V10  | yes  | no (not investigated)   |
| Softing OPC UA Client  | yes  | no ([issue filed](https://github.com/acplt/open62541/issues/370)) |
| Ignition Automation SCADA Client  | yes  | yes  | Enable subscriptions in server config
| CTT  | yes  | not tested  |
|freeopcua|yes|not tested
|CAS OPC UA Viewer|yes|not tested
|KEPServerEx|yes|yes | Based on a user-report
|TeslaSCADA|yes|not tested | Certificate is needed (otherwise scada closes connection)

## open62541-client connecting to server
| Server  | Read, Write, Browse | Subscriptions | Notes
| ------------- | ------------- | ------------- |--------- |
| UaDemoServer  | yes  | not tested |
| Siemens NET  | yes  | not tested |
| opcfoundation demo server  | yes  | not tested |
|MatrikonOPC UA Wrapper for COM Servers | yes | not tested |