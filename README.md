# http-microservice-for-bme280-bme68x-i2c-sensors

This is a standalone program the reads specific I2C sensors and presents the sensor data in a mini local HTTP-API following the Microservice pattern.

## Why

For multiple private projects I had the need for "easy" access to sensor data from a few environmental (Temperature/Humidty/Pressure) [I2C](https://en.wikipedia.org/wiki/I2C) sensors.

The vendor of these sensors (Bosch) publishes library code in [C](https://en.wikipedia.org/wiki/C_(programming_language)) (and I think [Python](https://en.wikipedia.org/wiki/Python_(programming_language))), so I wanted to use that, but I don't want my entire project to be forced into a specific language.

My private projects are mostly written in [Typescript](https://en.wikipedia.org/wiki/TypeScript) using [Node.js](https://en.wikipedia.org/wiki/Node.js) or [Go](https://en.wikipedia.org/wiki/Go_(programming_language)) or using [Bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) [shell scripts](https://en.wikipedia.org/wiki/Shell_script) and tools like [cURL](https://en.wikipedia.org/wiki/CURL) and [jq](https://en.wikipedia.org/wiki/Jq_(programming_language)).

Enter the world of [Microservices](https://en.wikipedia.org/wiki/Microservices) !!

When wrapping this "I2C reading program" in a HTTP-Microservicce, and compiling this into a single binary, it is super easy to run as a [daemon](https://en.wikipedia.org/wiki/Daemon_(computing))/service on any [Linux](https://en.wikipedia.org/wiki/Linux) or [Unix-like](https://en.wikipedia.org/wiki/Unix-like) system.

And then any other program can access this sensor data simply and uniformly via this local HTTP-API interface.

This is how the current beta version looks:
```
> curl http://127.0.0.1:8412/sensor

{"status": "success", "code": 200, "message": "read sensor.", "sensor": {"temp": 17.10419464111328, "humi": 61.657684326171875, "pres": 999.752685546875}}
```

## Intend

In this repo I intend to publish my http-microservice "wrapper" code for these popular I2C "Temperature/Humidty/Pressure" sensors:
- BME280 (=> [product/info](https://www.bosch-sensortec.com/en/products/environmental-sensors/humidity-sensors-bme280)) (=> [code/library](https://github.com/boschsensortec/BME280_SensorAPI))
- BME680 (=> [product/info](https://www.bosch-sensortec.com/en/news/iot-ready-environmental-sensor-bme680.html)) (=> [code/library](https://github.com/boschsensortec/BME68x_SensorAPI))

I have already successfully created this software and it is now (May 2026) running in my Lab in 3 long-term test sessions.

I need to clean up the code, add documentation, add Debian/Redhat init/daemon service scripts (I use Alpine OpenRC at the moment), and more testing/validation.

I will probably post the first release here in the coming 2 to 3 months.<br>
-- Create an Issue if you need this earlier (I could then publish the beta code).

## Vendor Libraries

```
# from: https://github.com/boschsensortec/BME280_SensorAPI
bme280.c
bme280.h
bme280_defs.h

# from: https://github.com/boschsensortec/BME68x_SensorAPI
bme68x.c
bme68x.h
bme68x_defs.h
```
