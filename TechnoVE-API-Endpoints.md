Here's a list of the different API endpoint the charging station has to offer.

## `GET` /station/get/info
Returns the information about the current status of the charging station.
Example output:
```jsonc
{
  "voltageIn": 240,
  "voltageOut": 0,
  "maxStationCurrent": 32,
  "maxCurrent": 8,
  "current": 0,
  "network_ssid": "wifi",
  "id": "00:00:00:00:00:00", # Mac address
  "auto_charge": true,
  "highChargePeriodActive": false,
  "normalPeriodActive": false,
  "maxChargePourcentage": 0.9, // Does nothing, might not be implemented
  "isBatteryProtected": false, // Does nothing, might not be implemented
  "inSharingMode": true,
  "energySession": 22.04,
  "energyTotal": 7814,
  "version": "1.82",
  "rssi": -79,
  "name": "station1",
  "lastCharge": "",
  "time": 1721331632,
  "isUpToDate": true,
  "isSessionActive": false,
  "conflictInSharingConfig": false,
  "isStaticIp": false,
  "status": 65
}
```

### Possible Statuses

This is a non exhaustive list of known statuses:
- 65: unplugged
- 66: plugged, waiting for the car
- 67: charging
- 72: grounding fault
- 83: out of the activation period
- 84: in high tariff period

## `GET` /station/get/statistic
Gets a list of past charging statistics. It has detailed statistics for the last 3 months and monthly statistics for each years the station has been active.

Example result:
```jsonc
{
  "detailedStatistics": "1719803075,1719848081,0.09\n1720047662,1720109751,20.09\n",
  "lastMonthDetailedStatistics": "1717215538,1717265256,6.14\n1717282920,1717289192,12.83\n1717292372,1717355588,34.97\n",
  "secondLastMonthDetailedStatistics": "1714525701,1714574502,23.99\n1714689601,1715096763,47.99\n",
  "years": [
    {
      "2021": "1,0.00,0\n2,0.00,0\n3,0.00,0\n4,0.00,0\n5,0.00,0\n6,0.00,0\n7,0.00,0\n8,0.00,0\n9,0.00,0\n10,13.70,1\n11,321.94,38\n12,486.47,45\n"
    },
    {
      "2022": "1,248.41,13\n2,369.45,26\n3,91.12,8\n4,21.28,1\n5,0.00,0\n6,0.00,0\n7,0.00,0\n8,0.00,0\n9,30.21,4\n10,27.93,5\n11,362.98,21\n12,388.99,16\n"
    },
    {
      "2023": "1,249.67,15\n2,575.58,27\n3,571.61,34\n4,354.82,27\n5,179.82,14\n6,0.00,0\n7,0.00,1\n8,0.00,0\n9,0.00,0\n10,228.92,15\n11,513.85,24\n12,387.15,12\n"
    },
    {
      "2024": "1,431.19,14\n2,532.84,33\n3,493.24,31\n4,405.17,24\n5,211.08,15\n6,0.00,0\n7,0.00,0\n8,0.00,0\n9,0.00,0\n10,0.00,0\n11,0.00,0\n12,0.00,0\n"
    }
  ]
}
```

For `detailedStatistics`, `lastMonthDetailedStatistics` and `secondLastMonthDetailedStatistics`, the data is arranged in 3 parts:
- Start timestamp of the charging session
- Stop timestamp
- How much kWh was provided

The values are comma separated and each entry is separated by a `\n`.
The stop timestamp will be 0 for the currently active session.

## `GET` /station/get/current/correcting/ratio
Gets the ratio set to correct the power measurement's accuracy.

Example output:
```jsonc
{
  "ratio": 0.95
}
```

This probably has an equivalent POST method, but it has not been investigated yet.

## `GET` /station/get/ntp/server
Gets the NTP server address used.

Example output:
```jsonc
{
  "address": "pool.ntp.org",
  "working": true
}
```

This probably has an equivalent POST method, but it has not been investigated yet.

## `GET` /station/network/get/logs
Gets some logs from the charging station.

Example result:
```jsonc
{
  "networkLogs": "Reconnection worked, connected to network : wifi_ssid(192.168.1.10)(18-7-2024 14h51);Deconnecte du reseau wifi_ssid(18-7-2024 13h24);Reconnection worked, connected to network : wifi_ssid(192.168.1.10)(17-7-2024 15h47);"
}
```

## `GET` /station/network/list
Gets a list of all available wifi access point that the station can detect, sorted by rssi.

Example result:
```jsonc
{
  "networks": [
    {
      "ssid": "Wifi_1",
      "bssid": "00:00:00:00:00:00",
      "rssi": -60
    },
    {
      "ssid": "Wifi_2",
      "bssid": "00:00:00:00:00:00",
      "rssi": -75
    },
    {
      "ssid": "Wifi_3",
      "bssid": "00:00:00:00:00:00",
      "rssi": -83
    },
    // [...]
  ]
}
```
## `GET` /station/get/schedule
Gets details related to the configured schedule for high tariff period and activation period.

Example output:
```jsonc
{
  "highPeriods": "sh=5:sm=50:eh=10:em=10:w=1-2-3-4-5-6-0;sh=16:sm=50:eh=22:em=10:w=1-2-3-4-5-6-0;sh=21:sm=0:eh=23:em=59:w=1-2-3-4-5-6-0;sh=0:sm=0:eh=1:em=0:w=1-2-3-4-5-6-0;sh=10:sm=0:eh=12:em=1:w=1-2-3-4-5-6-0;",
  "activationPeriods": "",
  "isActivationOn": false,
  "isHighOn": false
}
```

## `GET` /station/partage/get/config
Gets information about the current power sharing configuration

Example output:
```jsonc
{
  "name": "Mon partage",
  "uuid": "90e6f807-82a8-4101-9db1-877f48361040",
  "stations": [
    {
      "id": "00:00:00:00:00:00", // MAC address of the other station
      "ip": "192.168.1.11",
      "name": "Station_2",
      "current": 0,
      "configuredMaxCurrent": 24,
      "tempMaxCurrent": 48,
      "maxCurrent": 48,
      "isConnected": true,
      "isCharging": true,
      "isProcessing": false,
      "isVehiculeConnected": true,
      "isAutomatic": true
    },
    {
      "id": "00:00:00:00:00:00", // MAC address of this station
      "ip": "192.168.1.10",
      "name": "Station_1",
      "current": 0,
      "configuredMaxCurrent": 24,
      "tempMaxCurrent": 8,
      "maxCurrent": 32,
      "isConnected": true,
      "isCharging": false,
      "isProcessing": false,
      "isVehiculeConnected": false,
      "isAutomatic": true
    }
  ]
}
```

## `GET` /station/control/start
Starts charging the currently plugged in vehicle. If no vehicle is plugged in, the next vehicle to be plugged in will start charging right away.

> [!NOTE]  
> This does nothing when automatic charging mode is enabled.

## `GET` /station/control/stop
Stops charging the currently plugged in vehicle. 

> [!NOTE]  
> This does not work when automatic charging mode is enabled. If called, it will stop the charging but then restart almost immediately.

## `POST` /station/partage/set/config
Sets the power sharing config. This has to be set on multiple stations at the same time with the same values.

Request body:
```jsonc
{
  // GUID has to match between all the stations sharing power.
  "partageUuid": "90e6f807-82a8-4101-9db1-877f48361040",
  "partageName": "Mon partage",
  "configuredMaxCurrent": 24,
  "stations": [
    {
      "uuid": "00:00:00:00:00:00", // MAC address of the station
      "name": "Station_1", 
      "ipAddress": "192.168.1.10",
      "configuredMaxCurrent": 24,
      "maxCurrent": 32
    }
  ]
}
```

## `POST` /station/set/automatic
Enables or disables the automatic charging mode.

Request body:
```jsonc
{" activated": true}
```

## `POST` /station/control/partage

Request body:
```jsonc
{" stationNumber": 1, "current":48.0}
```

# Undocumented API endpoints

<details>

<summary>These endpoints have not yet been documented.</summary>

### /station/action/logs
### /station/action/status
### /station/add/statistic
### /station/charge/set/max
### /station/clear/statistic
### /station/connect
### /station/control/force/recovery
### /station/control/force/start
### /station/control/force/stop
### /station/control/force/suspension
### /station/control/status
### /station/delete/all/files
### /station/get/errors
### /station/get/network
### /station/get/public/info
### /station/history/logs
### /station/id
### /station/network/ack
### /station/network/config
### /station/network/get/fail
### /station/network/refresh
### /station/network/status
### /station/partage/request/current
### /station/partage/reset/config
### /station/partage/start/charge
### /station/partage/status
### /station/partage/test
### /station/ping
### /station/reset/factory
### /station/rfid/download
### /station/rfid/get/ids
### /station/rfid/publish
### /station/schedule/high/activate
### /station/schedule/high/add/period
### /station/schedule/high/get/periods
### /station/schedule/high/remove/period
### /station/schedule/normal/activate
### /station/schedule/normal/add/period
### /station/schedule/normal/get/periods
### /station/schedule/normal/remove/period
### /station/select
### /station/set/config
### /station/set/current/correcting/ratio
### /station/set/led
### /station/set/name
### /station/set/ntp/server
### /station/set/time
### /station/softreset
### /station/statistic/test
### /station/unselect
### /station/update

</details>
