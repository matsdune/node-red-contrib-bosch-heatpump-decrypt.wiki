## Gateway
### GET /gateway/uuid
```json
{
    "id": "/gateway/uuid",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "123456789",
    "allowedValues": [
        "123456789"
    ]
}
```
### GET /gateway/firmware
```
n/a
```
### GET /gateway/userpassword
```
n/a
```
### GET /gateway/versionFirmware
```json
{
    "id": "/gateway/versionFirmware",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "04.07.05"
}
```
### GET /gateway/versionHardware
```json
{
    "id": "/gateway/versionHardware",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "iCom_Low_NSC_v1"
}
```
### GET /gateway/boschSHPassword
```
n/a
```
### GET /gateway/portalPassword
```
n/a
```
### GET /gateway/knxPassword
```
n/a
```
### GET /gateway/haiPassword
```
n/a
```
### GET /gateway/DateTime
```json
{
    "id": "/gateway/DateTime",
    "type": "stringValue",
    "writeable": 1,
    "recordable": 0,
    "value": "2021-02-13T10:11:15"
}
```
### GET /gateway/instPassword
```
n/a
```
### GET /gateway/instAccess
```json
{
    "id": "/gateway/instAccess",
    "type": "stringValue",
    "writeable": 1,
    "recordable": 0,
    "value": "off",
    "allowedValues": [
        "off",
        "on"
    ]
}
```
### GET /gateway/instWriteAccess
```json
{
    "id": "/gateway/instWriteAccess",
    "type": "stringValue",
    "writeable": 1,
    "recordable": 0,
    "value": "off",
    "allowedValues": [
        "off",
        "on"
    ]
}
```
### GET /gateway/version
```
n/a
```
### GET /gateway/update/version
```json
n/a
```
### GET /gateway/update/request
```json
n/a
```
### GET /gateway/update/strategy
```json
n/a
```
### GET /gateway/update/status
```json
{
    "id": "/gateway/update/status",
    "type": "stringValue",
    "writeable": 0,
    "recordable": 0,
    "value": "completed",
    "allowedValues": [
        "inprogress",
        "completed",
        "interrupted"
    ]
}
```
### GET /gateway/logging/switch
```
n/a
```
### GET /gateway/logging/reqBusVar
```
n/a
```
### GET /gateway/logging/userAcceptance
```json
{
    "id": "/gateway/logging/userAcceptance",
    "type": "stringValue",
    "writeable": 1,
    "recordable": 0,
    "value": "false",
    "allowedValues": [
        "false",
        "true"
    ]
}
```