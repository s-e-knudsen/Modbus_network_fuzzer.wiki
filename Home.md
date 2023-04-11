## Welcome to the Modbus network fuzzer wiki!

### Installation
The installation  of the modbus fuzzer is done as follows. 

After you have downloaded the code from the GitHub page run the following i a terminal. It do require python3 to be installed 

_python3 -m pip install -r requirements.txt_

It is now ready to be started. 

### Running the fuzzer
The fuzzer is using arguments that is needed on the command line (when running the python file).
The structure is shown below. 

_python3 modbus.py IP Port_

The IP parameter it the IP address of the modbus device you want to fuzz. 
The Port parameter is the port number the modbus protocol is running on the device, normally port 502.

An example of the command is shown below
 
_Python3 modbus.py 10.10.10.10 502_

### The web interface


### Using the SQL Lite log information
Boofuzz that the Modbus fuzzer uses as the core fuzzer implements a SQL Lite database for logging. The Mudbus fuzzer uses this to inspect the fuzzing process.

So when a crash reboot or other happens due to  

