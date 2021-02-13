## System
### GET /system/brand
```json
{
    "id": "/system/brand",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "unknown",
    "allowedValues": [
        "unknown",
        "Bosch",
        "Junkers",
        "Buderus",
        "Nefit",
        "Sieger",
        "Tata",
        "Dakon",
        "Elm",
        "Boulter",
        "Vulcano",
        "Worcester",
        "British Gas",
        "IVT",
        "Geminox",
        "Neckar",
        "Zeus",
        "Milton"
    ]
}
```
### GET /system/systemType
```json
{
    "id": "/system/systemType",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "NSC_ICOM_GATEWAY",
    "allowedValues": [
        "NSC_ICOM_GATEWAY"
    ]
}
```
### GET /system/bus
```json
{
    "id": "/system/bus",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "EMS2_0",
    "allowedValues": [
        "No_Bus",
        "EMS1_0",
        "EMS2_0",
        "CAN"
    ]
}
```
### GET /system/busReq
```
n/a
```
### GET /system/info
```json
{
    "id": "/system/info",
    "type": "systeminfo",
    "recordable": 0,
    "writeable": 0,
    "values": [
        {
            "Tok": "8",
            "Id": "172",
            "Ver": "01.15",
            "No": "000000000000000000000000000000000000000000000000000000"
        },
        {
            "Tok": "16",
            "Id": "158",
            "Ver": "NF13.07",
            "No": "323533303835363830323831393837333737303634333900FFFFFF"
        }
    ]
}
```
### GET /system/minOutdoorTemp
```json
{
    "id": "/system/minOutdoorTemp",
    "type": "floatValue",
    "writeable": 1,
    "recordable": 0,
    "value": -35,
    "unitOfMeasure": "C",
    "minValue": -35,
    "maxValue": 10
}
```
### GET /system/healthStatus
```json
{
    "id": "/system/healthStatus",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "ok",
    "allowedValues": [
        "error",
        "maintenance",
        "ok"
    ]
}
```
### GET /system/sensors/temperatures/outdoor_t1
```json
{
    "id": "/system/sensors/temperatures/outdoor_t1",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 1,
    "value": -4.1,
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
### GET /system/sensors/temperatures/supply_t1_setpoint
```json
{
    "id": "/system/sensors/temperatures/supply_t1_setpoint",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 42,
    "unitOfMeasure": "C"
}
```
### GET /system/sensors/temperatures/supply_t1
```json
{
    "id": "/system/sensors/temperatures/supply_t1",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 41.9,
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
### GET /system/sensors/temperatures/return
```json
{
    "id": "/system/sensors/temperatures/return",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 38.1,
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
### GET /system/appliance/actualSupplyTemperature
```json
{
    "id": "/system/appliance/actualSupplyTemperature",
    "type": "floatValue",
    "writeable": 0,
    "recordable": 0,
    "value": 41.3,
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
### GET /system/holidayModes/hm1/startStop
> **Note!** Applies to hm1 - hm5
```json
{
    "id": "/system/holidayModes/hm1/startStop",
    "type": "stringValue",
    "writeable": 1,
    "recordable": 0,
    "value": "2017-01-01/2017-01-01"
}
```
### GET /system/holidayModes/hm1/assignedTo
> **Note!** Applies to hm1 - hm5
```json
{
    "id": "/system/holidayModes/hm1/assignedTo",
    "type": "arrayData",
    "writeable": 1,
    "recordable": 0,
    "values": [],
    "allowedValues": [
        "hc1",
        "hc2",
        "hc3",
        "hc4",
        "dhw1",
        "dhw2"
    ]
}
```
### GET /system/holidayModes/hm1/hcMode
> **Note!** Applies to hm1 - hm5
```json
{
    "id": "/system/holidayModes/hm1/hcMode",
    "type": "stringValue",
    "writeable": 1,
    "recordable": 0,
    "value": "FIX_TEMP",
    "allowedValues": [
        "FIX_TEMP",
        "OFF"
    ]
}
```
### GET /system/holidayModes/hm1/fixTemperature
> **Note!** Applies to hm1 - hm5
```json
{
    "id": "/system/holidayModes/hm1/fixTemperature",
    "type": "floatValue",
    "writeable": 1,
    "recordable": 0,
    "value": 17,
    "unitOfMeasure": "C",
    "minValue": 5,
    "maxValue": 30
}
```
### GET /system/holidayModes/hm1/dhwMode
> **Note!** Applies to hm1 - hm5
```json
{
    "id": "/system/holidayModes/hm1/dhwMode",
    "type": "stringValue",
    "writeable": 1,
    "recordable": 0,
    "value": "OFF",
    "allowedValues": [
        "OFF",
        "TD_OFF"
    ]
}
```
### GET /system/holidayModes/hm1/delete
> **Note!** Applies to hm1 - hm5
```json
n/a
```