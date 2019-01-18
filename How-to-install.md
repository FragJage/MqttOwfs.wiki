## Files copy

### Linux
After the build, you are in MqttOwfs folder.
- Copy daemon binary to /usr/bin :
`sudo cp src/bin/MqttOwfs /usr/bin`
- Copy configuration file to /etc :
`sudo cp MqttOwfs.conf /etc`

### Windows
(...)

## Start daemon
Before start, see [configuration page](https://github.com/FragJage/MqttOwfs/wiki/Configuration)

`sudo MqttOwfs -start`