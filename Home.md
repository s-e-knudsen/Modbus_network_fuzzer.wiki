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
When the fuzzer is started a web interface is started in addition to the console log where it is running. The web interface will be running on 127.0.0.1:26000 for the first session running. If you run multiple fuzzers the second uses 127.0.0.1:26001 etc. 

The picture below shows the web interface for a fuzzer running. 
 
![webui](https://user-images.githubusercontent.com/5167692/231165504-9b07ea22-2a10-4fa9-8618-c738a5f4f812.png)

### Using the SQL Lite logging information
Boofuzz that the Modbus fuzzer uses as the core fuzzer implements a SQL Lite database for logging. The Mudbus fuzzer uses this to inspect the fuzzing process.

So when a crash, reboot or other event happens due to the fuzzing it is possible to back and inspect the database to find out what event did the crash, reboot or other event. The data will be stored in a database file in the sub-folder bofuzz-results from where you run the fuzzer. The database can be opened with a SQL Lite browser or other database browser or editor. In this I use the SQL Lite browser.
 
![sql lite 1](https://user-images.githubusercontent.com/5167692/231168668-4cb77bf0-5132-4453-aed0-315d29d0439e.png)

Here a selected the browse data and selected the type = steps

To find the crash look from the bottom and up. 
You will se a lot of errors like connection closed, resetting target process etc. But keep going and look for a type = send right after a info that is sending xx bytes. This is shown in the fugue below. 
       
![sql lite 2](https://user-images.githubusercontent.com/5167692/231170104-2540585b-4940-45ad-b52c-4389ef371005.png)


When you click on the _blob_ the data that was sent is shown on the right. This is shown in the figure below. 

![sql lite 3](https://user-images.githubusercontent.com/5167692/231173713-cfbeeadd-9f61-401c-94de-982804205271.png)

Thats it - happy fuzzing  :-)  