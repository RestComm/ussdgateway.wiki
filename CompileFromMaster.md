# Step for compiling USSD GW from source (Ubuntu):
### sudo apt-get install maven2 openjdk-7-jdk
### export JBOSS_HOME=/path/to/your/jboss
### git clone https://github.com/RestComm/ussdgateway.git
### git br master
### mvn clean install
## copy http-client, http-servlet, jdbc, map, sip11 from jboss resource directory to /server/default/deploy