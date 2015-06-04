# SUNTANS initial conditions tutorial

SUNTANS initial conditions are handled with the `InitialCond` class that is buried in [sunboundary.py](../blob/master/SUNTANS/sunboundary.py). This class takes care of initializing the variables and writing to the NetCDF file amongst various other tasks.

To instantiate an initial condition object in python:

```python
from sunboundary import InitialCond

#Variables
suntanspath = '/path/to/my_suntans/grid/'
starttime = '20000101.0000' # Initial condition start time 'yyyymmdd.HHMM'

# Initialise the class
IC = InitialCond(suntanspath,starttime)

# Print out the class methods and attributes
print dir(IC)
```

##Generate idealized initial conditions

##Generate initial conditions using ROMS

##Generate initial conditions using HYCOM

##Generate initial conditions using an existing simulation
