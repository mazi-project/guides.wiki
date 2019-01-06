As soon as you have installed the sensor libraries to the Raspberry Pi, you should write a new python script in /root/back-end/lib folder in order to control and manage the sensor. This python script is used as the bridge between the actual sensor software libraries and the MAZI back-end scripts. The python script is responsible for taking measurements from the sensor and printing them in a predefined format to be readable from the back-end.

For the creation of the python script, you should keep in mind the following three conditions.

* ### The file name
***

The choice of the name is important since this name is used to register the sensor in the appropriate database during the monitoring process. We recommend you choose the name of the sensor followed by the **.py** suffix.
> To avoid unexpected errors, do not rename the script after the monitoring process has started.

_For example_

**sensehat.py, sht11.py**

They could be accepted names.


* ### 	The output
***
In order to be readable the measurements for the scripts of the back-end, the output should be in the following format. 

**NameOfTheMesurement** (space) **measurement**

_For example_

**temperature 23.4**

**humidity 40**

* ### 	Detect function 
***
This function is necessary to know if the sensor is properly integrated into the Raspberry Pi. Thus, your python script must accept the **--detect** argument as input and display the status of the sensor. More specifically, this function will print the name of the sensor when the sensor is properly connected to the Raspberry Pi and ready for use, otherwise it will print an empty string.