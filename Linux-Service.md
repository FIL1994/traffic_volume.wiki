> Note: the mongo db must be running first

Move [service file](/FIL1994/traffic_volume/blob/master/traffic_server.service) to ```/etc/systemd/system```.

Add the service
```sh
systemctl start traffic_server
```

Make it automatically start on boot
```sh
systemctl enable traffic_server
```

Check the status
```sh
systemctl status traffic_server
```

For more information see: https://medium.com/@benmorel/creating-a-linux-service-with-systemd-611b5c8b91d6