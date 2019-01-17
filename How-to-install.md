# How to install

## Files copy

### Linux
After the build, you are in MqttOwfs folder.
- Copy daemon binary to /usr/bin :
`sudo cp src/bin/MqttOwfs /usr/bin`
- Copy configuration file to /etc :
`sudo cp MqttOwfs.conf /etc

### Windows
(...)

## Configuration file

### Sample
```
[owfs]
server=127.0.0.1
port=4304
devicesinterval=5
valuesinterval=4
temperaturescale=C
pressurescale=Mbar
uncachedread=false

[mqtt]
server=127.0.0.1
port=1883
keepalive=300
topic=owfs

[log]
level=1
destination=cerr
module=
function=

[0589454659845/temperature9]
displayname = TemperatureSalon
round = 1
```

### owfs section
 - `server` to define owfs server ip address (default 127.0.0.1).
 - `port` to define owfs server port TCP (default 4304).
 - `devicesinterval` specifie interval to refresh devices list, in second (default 5)
 - `valuesinterval` specifie interval to refresh devices value, in second (default 4)
 - `temperaturescale` (default C)
 - `pressurescale` (default Mbar)
 - `uncachedread` (default false)


### owfs mqtt
(...)

## Start daemon
`sudo MqttOwfs -start`