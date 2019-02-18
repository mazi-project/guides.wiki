
## Configuring the data collection process
Since v2.4.4 it is extremely easy to gather data from your local community, 
using the Data Collection Framework that was developed. Through 
this framework, the administration of the toolkit is able to collect data 
from three different layers namely system actively,  sensor measurements 
and application statistics.
For this, you will need to  execute the following procedure;
Browse the Admin Panel of the MAZI Zone toolkit  (portal.mazizone.eu/admin), 
and then go to Monitoring section on the left side menu. There you will find 
the Details table of your toolkit which you need to edit it in order to enable 
the monitoring feature. 

![](https://drive.google.com/open?id=17nRof1pjYeZdg2sWbfkuU4AgWsdQioo-)

Thereafter, two new tables will appear on the Monitoring tab, the Monitoring Data and Sensors.
On the first one, you can gather information from the System activity and Application statistics 
of the toolkit. In order to start the monitoring procedure in any field you want, you need to click 
the blue one start button. On the popup window, you should specify the destination of the database 
(localhost or remote) as well as the appropriate metrics that you want to monitor. Thereafter, click 
the start button to activate the monitoring method. With the yellow one button, you can terminate 
the monitoring procedure and with the red one button, you are able to delete all the saved metrics from the localhost database. 

![](https://drive.google.com/open?id=1cqQe--iVbxUAKm1JMj2NSd8psrI7HWkn)

On the sensor table, you can gather information from the supported sensors that are integrated to 
the toolkit (Sensehat, sht11). In order to start the monitoring procedure, you will click the green start button, and then on the popup window, you need to specify the destination of the database (localhost or remote) as long as the duration and interval time of the monitoring procedure. Finally, click the start button to begin the monitoring method. Using the red one button, you can delete all the saved measurements in the localhost database.  


## Detailed guidelines for setting up your own Monitoring server

The Data Collection Framework that was developed for the MAZI Zone toolkit, can be installed 
in any server as a standalone software component.   By creating a collective server that it will 
gather data from several MAZI Zones deployed all over the world.

For this, you will need to  perform the following procedure on your own server;

* Clone the repository
```
sudo su
cd /root
git clone https://github.com/mazi-project/portal.git
```
* Prepare the database
```
cd portal
rake init
rake db:migrate
```
* Create and enable the service for the data collection framework
```
cp init/mazi-rest /etc/init.d/mazi-rest
chmod +x /etc/init.d/mazi-rest
update-rc.d mazi-rest enable
```
* Execution
```
service mazi-rest start
```
### Usage
You can access the web interface of the data collection service in the following URL:

http://portal.mazizone.eu:7654/maps/monitoring_map
