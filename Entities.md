# Entities 

Here is the list of all currently available entities in the integration. Most of them come directly from [Moonraker API](https://moonraker.readthedocs.io/en/latest/web_api/). 

## Sensor

Most of the sensor objects comes straight from the API. It is available [here](https://moonraker.readthedocs.io/en/latest/printer_objects/)

|Sensor Name| Description | Definition |
|---|---|---|
|Printer State| State of the Printer | From Moonraker API (printer info, state)|
|Printer Message| Printerg global message | From Moonraker API (printer info, state_message)|
|Current Print Sate| State of the print, available values ["standby", "printing", "paused", "complete", "cancelled", "error"] |From Moonraker API (print_stats, state)|
|Current Print Message| Message about current print |From Moonraker API (print_stats, message)|
|Current Display Message| Display Message, sent via `SET_DISPLAY_TEXT MSG=<message>` |From Moonraker API (display_status, message)|
|Extruder Temperature| Extruder Temperature |From Moonraker API (extruder, temperature)|
|Extruder Temperature Target| Extruder Temperature  Target|From Moonraker API (extruder, target)|
|Bed Temperature| Bed Temperature |From Moonraker API (heater_bed, temperature)|
|Bed Temperature Target| Bed Temperature  Target|From Moonraker API (heater_bed, target)|
|Filename| Filename of the current print|From Moonraker API (print_stats, filename)|
|print Projected Total Duration| Total predicted length of the print| Based on |
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||
|||

### Calculated percentage 

We have our own calculation of % of completeness (to mimic Mainsail UI). We assume the current job % completion rate is the midpoint between the % completed from the gcode file and the % of filament used (based on total filament prediction for the print)

## Camera

## Button