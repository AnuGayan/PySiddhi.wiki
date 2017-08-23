The following is a demo code on Siddhi App Management using PySiddhi4 DAS Client. This code retrieves the list of Siddhi Apps published in WSO2 DAS 4.0.

**Step 1** - Download, Compile and Run WSO2 DAS 4.0.
  - Obtain WSO2 DAS 4.0-M6 binary distribution from https://github.com/wso2/product-das/releases/tag/v4.0.0-M6.
  - Extract `wso2das-4.0.0-SNAPSHOT.zip` to a suitable location (say `DAS_HOME`).
  - Navigate to `DAS_Home/bin/` and run `sh worker.sh`.

**Step 2** - Load Python Imports.
```python
from PySiddhi4.das.DASClient import DASClient
```
**Step 3** - Connect to WSO2 DAS 4.0 via REST API and obtain SiddhiApp Management Client.
```python
dasPythonClient = DASClient('http://localhost:9090')
siddhiAppManagementClient = dasPythonClient.getSiddhiAppManagementClient()
```
**Step 4** - Obtain list of Siddhi Apps published in WSO2 DAS.
```python
print(siddhiAppManagementClient.listSiddhiApps())
```
**Receive Outputs**
```log
['TestSiddhiApp']
```
**Cleanup** - Stop WSO2 DAS 4.0 by sending Ctrl+C to terminal window running worker.sh. This would do a graceful shutdown.