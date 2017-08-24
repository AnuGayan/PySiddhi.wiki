Using _WSO2 DAS Client_ in _PySiddhi4_, following operations can be undertaken on _Siddhi App Management_ of _WSO2 DAS 4.0_.
* List all Siddhi Apps.
* Retrieve Siddhi App using name.
* Retrieve Status of Siddhi App.
* Save a new Siddhi App in DAS.
* Update a Siddhi App stored in DAS.
* Delete a Siddhi App stored in DAS.

# Pre-requisites
1. Install _PySiddhi4_ by following [Installation Guide](Installation-Guide).
2. WSO2 DAS 4.0 must be already installed and running. If not, follow the steps below.
  - Obtain WSO2 DAS 4.0-M6 binary distribution from https://github.com/wso2/product-das/releases/tag/v4.0.0-M6.
  - Extract `wso2das-4.0.0-SNAPSHOT.zip` to a suitable location (say `DAS_HOME`).
  - Navigate to `DAS_Home/bin/` and run `sh worker.sh`.

# List all Siddhi Apps
```python
from PySiddhi4.das.DASClient import DASClient

dasPythonClient = DASClient('http://localhost:9090') # host URL of DAS
siddhiAppManagementClient = dasPythonClient.getSiddhiAppManagementClient()

print(siddhiAppManagementClient.listSiddhiApps()) # prints a list of siddhi apps
```
# Retrieve Siddhi App using Name
```python
from PySiddhi4.das.DASClient import DASClient
dasPythonClient = DASClient('http://localhost:9090') # host URL of DAS
siddhiAppManagementClient = dasPythonClient.getSiddhiAppManagementClient()

app = siddhiAppManagementClient.retrieveSiddhiApp("TestSiddhiApp")
print(app)
```

# Retrieve Siddhi App Status
```python
from PySiddhi4.das.DASClient import DASClient
dasPythonClient = DASClient('http://localhost:9090') # host URL of DAS
siddhiAppManagementClient = dasPythonClient.getSiddhiAppManagementClient()

status = siddhiAppManagementClient.retrieveStatusSiddhiApp("TestSiddhiApp")
print (status) # prints status of siddhi app (active)
```

# Save new Siddhi App
```python
from PySiddhi4.das.DASClient import DASClient

dasPythonClient = DASClient('http://localhost:9090') # host URL of DAS
siddhiAppManagementClient = dasPythonClient.getSiddhiAppManagementClient()

siddhiApp = "@App:name('TestSiddhiApp1') \n" \
               "define stream FooStream (symbol string, price float, volume long); \n" \
               "@source(type='inMemory', topic='symbol', @map(type='passThrough')) \n" \
               "define stream BarStream (symbol string, price float, volume long); \n" \
               "from FooStream select symbol, price, volume insert into BarStream; \n"

if siddhiAppManagementClient.saveSiddhiApp(siddhiApp):
    print("Successfully saved!")
```
# Update a saved Siddhi App
```python
from PySiddhi4.das.DASClient import DASClient
from PySiddhi4.das.SiddhiAppManagement.SiddhiAppManagementClient import UpdateAppStatusResponse

dasPythonClient = DASClient('http://localhost:9090') # Host URL of DAS
siddhiAppManagementClient = dasPythonClient.getSiddhiAppManagementClient()

siddhiApp = "@App:name('TestSiddhiApp1') \n" \
               "define stream FooStream (symbol string, price float, volume long); \n" \
               "@source(type='inMemory', topic='symbol', @map(type='passThrough')) \n" \
               "define stream BarStream (symbol string, price float, volume long); \n" \
               "from FooStream select symbol, price, volume insert into BarStream; \n"

result = siddhiAppManagementClient.updateSiddhiApp(siddhiApp)
if result.name == UpdateAppStatusResponse.savedNew.name:
    print("Saved new Siddhi App")
elif result.name == UpdateAppStatusResponse.updated.name:
    print("Updated saved Siddhi App")
```
# Delete a Siddhi App
```python
from PySiddhi4.das.DASClient import DASClient

dasPythonClient = DASClient('http://localhost:9090') # host URL of DAS
siddhiAppManagementClient = dasPythonClient.getSiddhiAppManagementClient()

siddhiAppManagementClient.deleteSiddhiApp("TestSiddhiApp1") # returns True if successfully deleted
```