Welcome to the smart-home-wemos wiki!

This is an example to read data from influx, placed by a sensor.
It is assumed that your influxdb username is "username" and your password is "password", your database name is "dbname" and you are reading a value from temperature in a location (i.e.room) called heating.

curl -G 'http://raspberrypi.local:8086/query?pretty=true&u=username&p=password'  --data-urlencode "db=dbname" --data-urlencode "q=SELECT \"value\" FROM \"temperature\" WHERE \"room\"='heating'"