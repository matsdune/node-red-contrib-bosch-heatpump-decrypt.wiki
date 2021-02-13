
### GET /heatSources/info
```json
{
    "id": "/heatSources/info",
    "type": "systeminfo",
    "recordable": 0,
    "writeable": 0,
    "values": [
        {
            "Tok": "8",
            "Id": "20004",
            "Ver": "115",
            "No": "000000000000000000000000000000000000000000000000000000"
        }
    ]
}
```
### GET /heatSources/actualModulation
```json
{
    "id": "/heatSources/actualModulation",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 50,
    "unitOfMeasure": "%"
}
```
### GET /heatSources/burnerModulationSetpoint
```json
{
    "id": "/heatSources/burnerModulationSetpoint",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 49,
    "unitOfMeasure": "%"
}
```
### GET /heatSources/flameStatus
```json
{
    "id": "/heatSources/flameStatus",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "off",
    "allowedValues": [
        "off",
        "on"
    ]
}
```
### GET /heatSources/CHpumpModulation
```json
{
    "id": "/heatSources/CHpumpModulation",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 1,
    "unitOfMeasure": "%"
}
```
### GET /heatSources/actualSupplyTemperature
```json
{
    "id": "/heatSources/actualSupplyTemperature",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 42.1,
    "unitOfMeasure": "C",
    "state": [
        {
            "open": -3276.8
        },
        {
            "short": 3276.7
        }
    ]
}
```
### GET /heatSources/powerSetpoint
```json
{
    "id": "/heatSources/powerSetpoint",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 49,
    "unitOfMeasure": "%"
}
```
### GET /heatSources/fanSpeed_setpoint
```json
{
    "id": "/heatSources/fanSpeed_setpoint",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 0,
    "unitOfMeasure": "rpm"
}
```
### GET /heatSources/ChimneySweeper
```json
{
    "id": "/heatSources/ChimneySweeper",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "off"
}
```
### GET /heatSources/returnTemperature
```json
{
    "id": "/heatSources/returnTemperature",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 36.9,
    "unitOfMeasure": "C",
    "state": [
        {
            "open": -3276.8
        },
        {
            "short": 3276.7
        }
    ]
}
```
### GET /heatSources/numberOfStarts
```json
{
    "id": "/heatSources/numberOfStarts",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 2451,
    "unitOfMeasure": " "
}
```
### GET /heatSources/supplyTemperatureSetpoint
```json
{
    "id": "/heatSources/supplyTemperatureSetpoint",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 41,
    "unitOfMeasure": "C"
}
```
### GET /heatSources/applianceSupplyTemperature
```json
{
    "id": "/heatSources/applianceSupplyTemperature",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 43,
    "unitOfMeasure": "C",
    "state": [
        {
            "open": -3276.8
        },
        {
            "short": 3276.7
        }
    ]
}
```
### GET /heatSources/nominalCHPower
```json
{
    "id": "/heatSources/nominalCHPower",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 24,
    "unitOfMeasure": "kW"
}
```
### GET /heatSources/nominalDHWPower
```json
{
    "id": "/heatSources/nominalDHWPower",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 24,
    "unitOfMeasure": "kW"
}
```
### GET /heatSources/smartGridMode
```json

```
### GET /heatSources/evuActive
```json

```
### GET /heatSources/elecSolarCollectorActive
```json

```
### GET /heatSources/poolTemperature
```json
{
    "id": "/heatSources/poolTemperature",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": -3276.8,
    "unitOfMeasure": "C",
    "state": [
        {
            "open": -3276.8
        },
        {
            "short": 3276.7
        }
    ]
}
```
### GET /heatSources/outdoorType
```json

```
### GET /heatSources/indoorType
```json

```
### GET /heatSources/delayTimer
```json
{
    "id": "/heatSources/delayTimer",
    "type": "arrayData",
    "writeable": 0,
    "recordable": 0,
    "values": [
        "alarm",
        "dhw",
        "ch"
    ],
    "allowedValues": [
        "warm",
        "compStart",
        "integrator",
        "addIntegrator",
        "alarm",
        "dhw",
        "ch",
        "mixer",
        "hc1CoolStart",
        "hc2CoolStart",
        "hc3CoolStart",
        "hc4CoolStart",
        "hc1HeatStart",
        "hc2HeatStart",
        "hc3HeatStart",
        "hc4HeatStart",
        "hc1CoolStop",
        "hc2CoolStop",
        "hc3CoolStop",
        "hc4CoolStop",
        "hc1HeatStop",
        "hc2HeatStop",
        "hc3HeatStop",
        "hc4HeatStop"
    ]
}
```
### GET /heatSources/heating/extBlocked
```json
n/a
```
### GET /heatSources/Source/Compressor/extBlocked
```
n/a
```
### GET /heatSources/Source/Compressor/power
```
n/a
```
### GET /heatSources/Source/eHeater/extBlocked
```
n/a
```
### GET /heatSources/Source/eHeater/dhw
```
n/a
```
### GET /heatSources/Source/eHeater/status
```
n/a
```
### GET /heatSources/sensors/evaporatorTemp
```
n/a
```
### GET /heatSources/sensors/compressorTemp
```
n/a
```
### GET /heatSources/workingTime/totalSystem
```json
{
    "id": "/heatSources/workingTime/totalSystem",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 20378440,
    "unitOfMeasure": "s"
}
```
### GET /heatSources/workingTime/secondBurner
```json
{
    "id": "/heatSources/workingTime/secondBurner",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 0,
    "unitOfMeasure": "mins"
}
```
### GET /heatSources/workingTime/centralHeating
```json
{
    "id": "/heatSources/workingTime/centralHeating",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 0,
    "unitOfMeasure": "mins"
}
```
### GET /heatSources/fuelCell
```json
{
    "id": "/heatSources/fuelCell",
    "type": "refEnum",
    "references": []
}
```
### GET /heatSources/energyMonitoring/consumption
```json
{
    "id": "/heatSources/energyMonitoring/consumption",
    "type": "floatValue",
    "writeable": 1,
    "recordable": 0,
    "value": 4559,
    "unitOfMeasure": "kWh",
    "minValue": 0,
    "maxValue": 135780000
}
```
### GET /heatSources/energyMonitoring/correctionFactor
```json
{
    "id": "/heatSources/energyMonitoring/correctionFactor",
    "type": "floatValue",
    "writeable": 1,
    "recordable": 0,
    "value": 0.8,
    "unitOfMeasure": " ",
    "minValue": 0.7,
    "maxValue": 1.3
}
```
### GET /heatSources/energyMonitoring/maxTankLevel
```json
{
    "id": "/heatSources/energyMonitoring/maxTankLevel",
    "type": "floatValue",
    "writeable": 1,
    "recordable": 0,
    "value": 0,
    "unitOfMeasure": "kWh",
    "minValue": 0,
    "maxValue": 135780000
}
```
### GET /heatSources/energyMonitoring/minTankLevel
```json
{
    "id": "/heatSources/energyMonitoring/minTankLevel",
    "type": "floatValue",
    "writeable": 1,
    "recordable": 0,
    "value": 0,
    "unitOfMeasure": "kWh",
    "minValue": 0,
    "maxValue": 135780000
}
```
### GET /heatSources/energyMonitoring/tankLevel
```json
{
    "id": "/heatSources/energyMonitoring/tankLevel",
    "type": "floatValue",
    "writeable": 1,
    "recordable": 0,
    "value": 0,
    "unitOfMeasure": "kWh",
    "minValue": 0,
    "maxValue": 135780000
}
```
### GET /heatSources/energyMonitoring/startDateTime
```json
{
    "id": "/heatSources/energyMonitoring/startDateTime",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "2021-02-09T20:55:19"
}
```
### GET /heatSources/hs1/info
```json
{
    "id": "/heatSources/hs1/info",
    "type": "systeminfo",
    "recordable": 0,
    "writeable": 0,
    "values": [
        {
            "Tok": "8",
            "Id": "20004",
            "Ver": "115",
            "No": "000000000000000000000000000000000000000000000000000000"
        }
    ]
}
```
### GET /heatSources/hs1/actualModulation
```json
{
    "id": "/heatSources/hs1/actualModulation",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 50,
    "unitOfMeasure": "%"
}
```
### GET /heatSources/hs1/flameStatus
```json
{
    "id": "/heatSources/hs1/flameStatus",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "off",
    "allowedValues": [
        "off",
        "on"
    ]
}
```
### GET /heatSources/hs1/type
```json
{
    "id": "/heatSources/hs1/type",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "Heatpump",
    "allowedValues": [
        "No_Appliance",
        "OilBoiler",
        "GasBoiler",
        "Heatpump",
        "unknownBoiler"
    ]
}
```
### GET /heatSources/ch/energyMonitoring/outputProduced
```
n/a
```
### GET /heatSources/ch/energyMonitoring/eheater
```
n/a
```
### GET /heatSources/ch/energyMonitoring/compressor
```
n/a
```
### GET /heatSources/ch/energyMonitoring/workingTime
```
n/a
```
### GET /heatSources/ch/energyMonitoring/numberOfStarts
```
n/a
```
### GET /heatSources/dhw/energyMonitoring/outputProduced
```
n/a
```
### GET /heatSources/dhw/energyMonitoring/eheater
```
n/a
```
### GET /heatSources/dhw/energyMonitoring/compressor
```
n/a
```
### GET /heatSources/dhw/energyMonitoring/workingTime
```
n/a
```
### GET /heatSources/dhw/energyMonitoring/numberOfStarts
```
n/a
```
### GET /heatSources/pool/energyMonitoring/outputProduced
```
n/a
```
### GET /heatSources/pool/energyMonitoring/eheater
```
n/a
```
### GET /heatSources/pool/energyMonitoring/compressor
```
n/a
```
### GET /heatSources/pool/energyMonitoring/workingTime
```
n/a
```
### GET /heatSources/pool/energyMonitoring/numberOfStarts
```
n/a
```
### GET /heatSources/cooling/extBlocked
```
n/a
```
### GET /heatSources/cooling/energyMonitoring/consumedEnergy
```
n/a
```
### GET /heatSources/cooling/energyMonitoring/outputProduced
```
n/a
```
### GET /heatSources/cooling/energyMonitoring/compressor
```
n/a
```
### GET /heatSources/cooling/energyMonitoring/workingTime
```
n/a
```
### GET /heatSources/cooling/energyMonitoring/numberOfStarts
```
n/a
```
### GET /heatSources/total/energyMonitoring/consumedEnergy
```
n/a
```
### GET /heatSources/total/energyMonitoring/outputProduced
```
n/a
```
### GET /heatSources/total/energyMonitoring/eheater
```
n/a
```
### GET /heatSources/total/energyMonitoring/compressor
```
n/a
```
### GET /heatSources/total/energyMonitoring/workingTime
```
n/a
```
### GET /heatSources/total/energyMonitoring/numberOfStarts
```
n/a
```
### GET /heatSources/electricGrid
```json
{
    "id": "/heatSources/electricGrid",
    "type": "refEnum",
    "references": []
}
```