
## Configuring the data collection process
Since v2.4.4 it is extremely easy to gather data from your local community, 
using the Data Collection Framework that was developed. Through 
this framework, the administration of the toolkit is able to collect data 
from three different layers; namely, system activity, sensor measurements 
and application statistics.

For this, you will need to  execute the following procedure:

Browse the Admin Panel of the MAZI Zone toolkit  (portal.mazizone.eu/admin), 
and then go to Monitoring section on the left side menu. There you will find
the Details table of your toolkit which you need to edit it in order to enable
the monitoring feature. 

[[/images/inactiveMonitoring.PNG]]

Thereafter, the Monitoring table will appear.
On this table, you can gather information from the system activity and application statistics
of the toolkit. In order to start the monitoring procedure, you have to click on
the blue one start button. Then a popup window will appear where you should specify the destination of the database (localhost or remote) as well as the appropriate metrics that you want to monitor. Thereafter, you should click on the start button in order to activate the monitoring method. With the yellow one button, you can terminate the monitoring procedure while with the red one, you are able to delete all the saved metrics from the localhost database. 

[[/images/activeMonitoring.PNG]]

Moreover, in case you have integrated a sensor to the toolkit, only then the Sensor table will appear. On this table, you can gather information from the supported sensors that are integrated to
the toolkit (Sensehat, sht11). In order to start the monitoring procedure, you have to click the green start button. Afterword, a popup window will appear where you need to specify the destination of the database (localhost or remote) as well as the duration and interval time of the monitoring procedure. Finally, you should click on the start button to begin the monitoring method. Using the red one button, you can delete all the saved measurements in the localhost database.  


## Detailed guidelines for setting up your own Monitoring server

The Data Collection Framework that was developed for the MAZI Zone toolkit, can be installed
in any server as a standalone software component.   By creating a collective server that it will
gather data from several MAZI Zones deployed all over the world.

For this, you will need to  perform the following procedure on your own server:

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
