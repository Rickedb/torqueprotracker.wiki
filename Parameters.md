# Incoming parameters list

|Parameters|Meaning|Unit|
|----------|-------|----|
|v|Version|None|
|session| Current app session|None|
|id|ODB2 Id ???|None|
|time| event timestamp|bigint/datetime|
|kff122e| 0-100kph Time|seconds|
|kff1278| 0-100mph Time|seconds|
|kff124f| 0-200kph Time|seconds|
|kff1277| 0-30mph Time|seconds|
|kff122d| 0-60mph Time|seconds|
|kff122f| 1/4 mile Time|seconds|
|kff1230| 1/8 mile Time|seconds|
|kff1264| 100-0kph Time|seconds|
|kff1280| 100-200kph Time|seconds|
|kff1260| 40-60mph Time|seconds|
|kff1265| 60-0mph Time|seconds|
|kff125e| 60-120mph Time|seconds|
|kff1276| 60-130mph Time|seconds|
|k47| Absolute Throttle Position B|%|
|kff1223|Acceleration Sensor (Total)|g|
|kff1220|Acceleration Sensor (X axis)|g|
|kff1221|Acceleration Sensor (Y axis)|g|
|kff1222|Acceleration Sensor (Z Axis)|g|
|k49|Accelerator Pedal Position D|%|
|k4a|Accelerator Pedal Position E|%|
|k4b|Accelerator Pedal Position F|%|
|kff124d|Air Fuel Ratio (Commanded)||
|kff1249|Air Fuel Ratio (Measured)||
|k12|Air Status||
|k46|Ambient air temperature|ºC|
|kff129a|Android Device Battery Level|%|
|kff1263|Average Trip Speed (Whilst Moving Only)|km/h|
|kff1272|Average Trip Speed (Whilst Stopped or Moving)|km/h|
|kff1270|Barometer (On Android device)|mb|
|k33|Barometric pressure (from vehicle)|kPa|
|k3c|Catalyst Temperature (Bank 1 Sensor 1)|ºC|
|k3e|Catalyst Temperature (Bank 1 Sensor 2)|ºC|
|k3d|Catalyst Temperature (Bank 2 Sensor 1)|ºC|
|k3f|Catalyst Temperature (Bank 2 Sensor 2)|ºC|
|kff1258|CO2 (Average)|g/km|
|kff1257|CO2 (Instantaneous)|g/km|
|k44|Commanded Equivalence Ratio (lambda)||
|kff126d|Cost per mile/km (Instant)|$/km|
|kff126e|Cost per mile/km (Trip)|$/km|
|kff126a|Distance to empty (Estimated)|km|
|k31|Distance Travelled Since Codes Cleared|km|
|k21|Distance Travelled With MIL/CEL Lit|km|
|k2c|EGR Commanded|%|
|k2d|EGR Error|%|
|k5|Engine Coolant Temperature|ºC|
|kff1273|Engine kW (At the Wheels)|kW|
|k4|Engine Load|%|
|k43|Engine Load (Absolute)|%|
|k5c|Engine Oil Temperature|ºC|
|kc|Engine RPM|rpm|
|k52|Ethanol Fuel %|%|
|k32|Evap System Vapor Pressure|Pa|
|k78|Exhaust Gas Temperature Bank 1 Sensor 1|ºC|
|k79|Exhaust Gas Temperature Bank 2 Sensor 1|ºC|
|kff125c|Fuel Cost (Trip)|$|
|kff125d|Fuel Flow Rate/Hour|l/hr|
|kff125a|Fuel Flow Rate/Minute|cc/min|
|k2f|Fuel Level (From Engine ECU)|%|
|ka|Fuel Pressure|kPa|1|0|0|765);
|k23|Fuel Rail Pressure|kPa|
|k22|Fuel Rail Pressure (Relative to Manifold Vacuum)|kPa|
|kff126b|Fuel Remaining (Calculated From Vehicle Profile)|%|
|k3|Fuel Status|float|
|k7|Fuel Trim Bank 1 Long Term|%|
|k14|Fuel Trim Bank 1 Sensor 1|%|
|k15|Fuel Trim Bank 1 Sensor 2|%|
|k16|Fuel Trim Bank 1 Sensor 3|%|
|k17|Fuel Trim Bank 1 Sensor 4|%|
|k6|Fuel Trim Bank 1 Short Term|%|
|k9|Fuel Trim Bank 2 Long Term|%|
|k18|Fuel Trim Bank 2 Sensor 1|%|
|k19|Fuel Trim Bank 2 Sensor 2|%|
|k1a|Fuel Trim Bank 2 Sensor 3|%|
|k1b|Fuel Trim Bank 2 Sensor 4|%|
|k8|Fuel Trim Bank 2 Short Term|%|
|kff1271|Fuel Used (Trip)|l|
|kff1239|GPS Accuracy|m|
|kff1010|GPS Altitude|m|
|kff123b|GPS Bearing|degrees|
|kff1006|GPS Latitude|degrees|
|kff1005|GPS Longitude|degrees|
|kff123a|GPS Satellites||
|kff1237|GPS vs OBD Speed Difference|km|
|kff1226|Horsepower (At the Wheels)|hp|
|kf|Intake Air Temperature|ºC|
|kb|Intake Manifold Pressure|kPa|
|kff1203|Kilometers Per Litre (Instant)|kpl|
|kff5202|Kilometers Per Litre (Long Term Average)|kpl|
|kff1207|Litres Per 100 Kilometer (Instant)|l/100km|
|kff5203|Litres Per 100 Kilometer (Long Term Average)|l/100km|
|k10|Mass Air Flow Rate|g/s|
|kff1201|Miles Per Gallon (Instant)|mpg|
|kff5201|Miles Per Gallon (Long Term Average)|mpg|
|k24|O2 Sensor1 Equivalence Ratio||
|k34|O2 Sensor1 Equivalence Ratio (Alternate)||
|kff1240|O2 Sensor1 Wide-range Voltage|Volts|
|k25|O2 Sensor2 Equivalence Ratio||
|kff1241|O2 Sensor2 Wide-range Voltage|Volts|
|k26|O2 Sensor3 Equivalence Ratio||
|kff1242|O2 Sensor3 Wide-range Voltage|Volts|
|k27|O2 Sensor4 Equivalence Ratio||
|kff1243|O2 Sensor4 Wide-range Voltage|Volts|
|k28|O2 Sensor5 Equivalence Ratio||
|kff1244|O2 Sensor5 Wide-range Voltage|Volts|
|k29|O2 Sensor6 Equivalence Ratio||
|kff1245|O2 Sensor6 Wide-range Voltage|Volts|
|k2a|O2 Sensor7 Equivalence Ratio||
|kff1246|O2 Sensor7 Wide-range Voltage|Volts|
|k2b|O2 Sensor8 Equivalence Ratio||
|kff1247|O2 Sensor8 Wide-range Voltage|Volts|
|kff1214|O2 Volts Bank 1 Sensor 1|Volts|
|kff1215|O2 Volts Bank 1 Sensor 2|Volts|
|kff1216|O2 Volts Bank 1 Sensor 3|Volts|
|kff1217|O2 Volts Bank 1 Sensor 4|Volts|
|kff1218|O2 Volts Bank 2 Sensor 1|Volts|
|kff1219|O2 Volts Bank 2 Sensor 2|Volts|
|kff121a|O2 Volts Bank 2 Sensor 3|Volts|
|kff121b|O2 Volts Bank 2 Sensor 4|Volts|
|kff1296|Percentage of City Driving|%|
|kff1297|Percentage of Highway Driving|%|
|kff1298|Percentage of Idle Driving|%|
|k5a|Relative Accelerator Pedal Position|%|
|k45|Relative Throttle Position|%|
|k1f|Run Time Since Engine Start|s|
|kff1001|Speed (GPS)|km|
|kd|Speed (OBD)|km|
|k11|Throttle Position (Manifold)|%|
|kff124a|Tilt (x)||
|kff124b|Tilt (y)||
|kff124c|Tilt (z)||
|ke|Timing Advance|degrees|
|kff1225|Torque|ft-lb|
|kfe1805|Transmission Temperature (Method 1)|ºC|
|kb4|Transmission Temperature (Method 2)|ºC|
|kff1206|Trip Average KPL|kpl|
|kff1208|Trip Average Litres/100 KM|l/100km|
|kff1205|Trip Average MPG|mpg|
|kff1204|Trip Distance|km|
|kff120c|Trip Distance (Stored in Vehicle Profile)|km|
|kff1266|Trip Time (Since Journey Start)|s|
|kff1268|Trip Time (Whilst Moving)|s|
|kff1267|Trip Time (Whilst Stationary)|s|
|kff1202|Turbo Boost & Vacuum Gauge|psi|
|k42|Voltage (Control Module)|Volts|
|kff1238|Voltage (OBD Adapter)|Volts|
|kff1269|Volumetric Efficiency (Calculated)|%|