### Battery Discharge Curve
The first example available for the KEL103 is a battery capacity testing system. This will load a battery at some fixed discharge rate until the battery has reached a cut off voltage. The parameters of the test can be set at the beginning of the file.  

```python
#test proporties
cutOffVoltage = 2.0
dischargeRate = 5.0
``` 
Once the test is finished you will have a nice graph showing you the batteries discharge curve. 

![](https://github.com/Mango-kid/py-korad/raw/master/examples/test_1552594291.9677322.png)