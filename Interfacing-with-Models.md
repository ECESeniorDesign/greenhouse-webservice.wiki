To interface sensors with the model structure in the web service, be sure to do the following:

* Add the greenhouse-webservice directory to `sys.path`
* Ensure that your sensor's name is in `SensorDataPoint.SENSORS` (in app/models.py). If it is not, add it.
    * For example, if you had a conductivity sensor, ensure that "conductivity" is in `SensorDataPoint.SENSORS`

In your sensor code, add to the top:

```python
import app.models as models
from app.config import DATABASE
models.lazy_record.connect_db(DATABASE)
```

Assuming that you are trying to save a "conductivity" sensor value for the plant in slot 1, write:

```python
# slot is 1 or 2, and corresponds to which spot in the greenhouse the sensor is measuring
slot = 1
sensor_name = "conductivity"
sensor_value = 87.5
plant = models.Plant.for_slot(slot, raise_if_not_found=False)
if plant:
    plant.record_sensor(sensor_name, sensor_value)
```