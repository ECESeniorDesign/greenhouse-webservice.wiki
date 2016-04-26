## Plant API

### GET /api/plants

Lists all plants and the water level.

#### Status Codes

200 on success

#### Example Return Payload (on success)

```
{
  "plants": [
       {
           "name": "testPlant",
           "photo_url": "testPlant.png",
           "slot_id": 1,
           "plant_database_id": 1
       }
   ],
   "water_level": 51
}
```

### GET /api/plants/:id

Shows detailed information about the plant in slot `:id` (`slot_id` == `:id`).

#### Status Codes

200 on success

404 if no plant in with `slot_id` == `:id`

#### Example Return Payload (on success)

```
{
   "name": "testPlant",
   "photo_url": "testPlant.png",
   "light": {
       "current": 53.0,
       "ideal": 50.0,
       "tolerance": 10.0,
   },
   "water": {
       "current": 0.63,
       "ideal": 0.57,
       "tolerance": 0.3,
   },
   "humidity": {
       "current": 45.0,
       "ideal": 20.0,
       "tolerance": 10.0,
   },
   "temperature": {
       "current": 18.0,
       "ideal": 11.2,
       "tolerance": 15.3,
   },
   "mature_on": "Sun, 10 Jan 2016 00:00:00 GMT",
   "slot_id": 1,
   "plant_database_id": 1
}
```

### POST /api/plants

Add plant to greenhouse.

#### Status Codes

200 on success

400 if invalid parameters

#### Example Required Parameters (JSON)

Requires `plant_database_id` corresponding with the id of the plant in the
Plant Database and `slot_id`corresponding to the number of the slot the plant
will be placed in.

```
{
  "plant_database_id": 1,
  "slot_id": 1
}
```

#### Example Return Payload (on success)

```
{
   "name": "testPlant",
   "photo_url": "testPlant.png",
   "light": {
       "current": 53.0,
       "ideal": 50.0,
       "tolerance": 10.0
   },
   "water": {
       "current": 0.63,
       "ideal": 0.57,
       "tolerance": 0.3
   },
   "humidity": {
       "current": 45.0,
       "ideal": 20.0,
       "tolerance": 10.0
   },
   "temperature": {
       "current": 18.0,
       "ideal": 11.2,
       "tolerance": 15.3
   },
   "mature_on": "Sun, 10 Jan 2016 00:00:00 GMT",
   "slot_id": 1,
   "plant_database_id": 1
}
```

### DELETE /api/plants/:id

Remove plant in slot `:id` from greenhouse.

#### Status Codes

204 on success

404 if no plant with `slot_id` == `:id`

## Plant Setting API

### GET /api/plants/:id/settings

List all conditions for notifications for the plant in slot `:id`.

#### Status Codes

200 on success

404 if no plant with `slot_id` == `:id`

#### Example Return Payload (on success)

```
{
    "settings": [
        {
            "id": 1,
            "sensor_name": "light",
            "deviation_time": 3,
            "deviation_percent": 15
        },
        {
            "id": 2,
            "sensor_name": "water",
            "deviation_time": 0.25,
            "deviation_percent": 20
        }        
    ]
}
```

### POST /api/plants/:id/settings

Add new condition for notification for the plant in slot `:id`.

#### Status Codes

200 on success

400 if invalid parameters

404 if no plant with `slot_id` == `:id`

#### Example Required Parameters (JSON)

Requires `sensor_name` (must be a valid sensor name), `deviation_time` and `deviation_percent`.

```
{
    "sensor_name": "light",
    "deviation_time": 5,
    "deviation_percent": 5
}
```

### POST /api/plants/:id/settings/:sid

Update notification condition with id `sid`.

#### Status Codes

200 on success

400 if invalid parameters

404 if no plant with `slot_id` == `:id` or no notification condition with `id` == `:sid`

#### Example Required Parameters (JSON)

Requires `sensor_name` (must be a valid sensor name), `deviation_time` and `deviation_percent`.

```
{
    "sensor_name": "light",
    "deviation_time": 5,
    "deviation_percent": 5
}
```

### DELETE /api/plants/:id/settings/:sid

Delete notification condition with id `sid`.

#### Status Codes

200 on success

404 if no plant with `slot_id` == `:id` or no notification condition with `id` == `:sid`

## Plant Log API

### GET /plants/:id/logs

All sensor points in the last 4 minutes for plant with `slot_id` == `:id`.

#### Status Codes

200 on success

404 if no plant with `slot_id` == `:id` or no notification condition with `id` == `:sid`

#### Example Return Payload (on success)

```
{
  "history": {
    "humidity": {
      "labels": ["", "", "", "", "", "", "", ""],
      "datasets": [
                      {
                          "fillColor": "rgba(220,220,220,0.2)",
                          "strokeColor": "rgba(220,220,220,1)",
                          "pointColor": "rgba(220,220,220,1)",
                          "pointStrokeColor": "#fff",
                          "data": [82.1, 15.7, 11.2, 19.7, 96.4, 11.2, 19.7, 96.4]
                      }
                  ]
    },
    "light": {
      "labels": ["", "", "", "", "", "", "", ""],
      "datasets": [
                      {
                          "fillColor": "rgba(220,220,220,0.2)",
                          "strokeColor": "rgba(220,220,220,1)",
                          "pointColor": "rgba(220,220,220,1)",
                          "pointStrokeColor": "#fff",
                          "data": [82.1, 15.7, 11.2, 19.7, 96.4, 11.2, 19.7, 96.4]
                      }
                  ]
    },
    "water": {
      "labels": ["", "", "", "", "", "", "", ""],
      "datasets": [
                      {
                          "fillColor": "rgba(220,220,220,0.2)",
                          "strokeColor": "rgba(220,220,220,1)",
                          "pointColor": "rgba(220,220,220,1)",
                          "pointStrokeColor": "#fff",
                          "data": [82.1, 15.7, 11.2, 19.7, 96.4, 11.2, 19.7, 96.4]
                      }
                  ]
    },
    "temperature": {
      "labels": ["", "", "", "", "", "", "", ""],
      "datasets": [
                      {
                          "fillColor": "rgba(220,220,220,0.2)",
                          "strokeColor": "rgba(220,220,220,1)",
                          "pointColor": "rgba(220,220,220,1)",
                          "pointStrokeColor": "#fff",
                          "data": [82.1, 15.7, 11.2, 19.7, 96.4, 11.2, 19.7, 96.4]
                      }
                  ]
    }
  },
  "ideal": [
    {
        "label": "light",
        "value": 98.5,
        "color": "#FDB45C",
        "highlight": "#FFC870"
    },
    {
        "label": "water",
        "value": 98.5,
        "color": "#FDB45C",
        "highlight": "#FFC870"
    },
    {
        "label": "temperature",
        "value": 98.5,
        "color": "#FDB45C",
        "highlight": "#FFC870"
    },
    {
        "label": "humidity",
        "value": 98.5,
        "color": "#FDB45C",
        "highlight": "#FFC870"
    }
  ]
}
```

## Plant Setting API

### GET /api/settings

List all control elements, their current settings and status.

#### Status Codes

200 on success

#### Example Return Payload (on success)

```
{
    "fan": {
        "enabled": true,
        "id": 1,
        "active": false,
        "active_start": "00:12:30",
        "active_end": "01:11:15"
    },
    "light": {
        "enabled": true,
        "id": 2,
        "active": false,
        "active_start": "00:12:30",
        "active_end": "01:11:15"
    },
    "pump": {
        "enabled": true,
        "id": 3,
        "active": false,
        "active_start": "00:12:30",
        "active_end": "01:11:15"
    }
}
```

### POST /api/settings/:id

Update the settings and status of control with id `:id`.

#### Status Codes

200 on success

400 if invalid parameters

404 if no control with `id` == `:id`

#### Example Required Parameters (JSON)

```
{
    "enabled": false,
    "active": false,
    "active_start": "00:12:30",
    "active_end": "01:11:15"
}
```

## Notification Settings API

### GET /api/notification_settings

Return whether the greenhouse should notify on plant status and/or required greenhouse maintainance. Also returns data on notification methods.

#### Status Codes

200 on success

#### Example Return Payload (on success)

```
{
  "email": true,
  "push": false,
  "notify_plants": false,
  "notify_maintenance": true
}
```

### POST /api/settings/:id

Update whether the greenhouse should notify on plant status and/or required greenhouse maintainance. Also update data on notification methods.

#### Status Codes

200 on success

400 if invalid parameters

#### Example Required Parameters (JSON)

```
{
  "email": true,
  "push": false,
  "notify_plants": false,
  "notify_maintenance": true
}
```

## Devices API

### POST /api/devices

Add a device to the list of devices to be notified. Uses iOS device ids.

#### Status Codes

200 on success

400 if invalid parameters

#### Example Required Parameters (JSON)

```
{
  "device_id": "DEVICE_ID"
}
```

