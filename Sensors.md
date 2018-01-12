Supported sensors:
* [Moisture](Moisture)

If you didn't find sensor which you need, please feel free to contribute to our project. 👍 

More sensors will be supported. 

# Custom sensor

## Single pin input

All you need to connect a sensor with single pin digital or analog output is to define sensor connection in host settings. Host settings are located in: `$project-repository/Habarama/ansible/host_vars`.

### Host settings example

```
"sensors": [
    {
      "name": "Plant1",
      "type": "water",
      "channel": 0,
      "pin": 21
    },
    {
      "name": "Plant1",
      "type": "light",
      "channel": 0,
      "pin": 22
    },
    {
      "name": "Plant2",
      "type": "water",
      "channel": 0,
      "pin": 20
    }
  ]
```

[More about host settings.](Raspberry)

## Complex input

Currently no complex input is supported. To read multi pin input you need to modify client.
