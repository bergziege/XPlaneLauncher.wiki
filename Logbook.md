# Logbook

## Common

- List of entries per plane/livery
- Manual or tacview import
- At least start/end point and flight time (all locations if imported from tacview)
  - Alt/speed graph in future releases if tacview import

## Data

- separate folder per plane/livery
- Metadata stored as json per entry (flight time, note, overall duration, distance, start time, manual/imported entry ...)
- flightpath stored as geojson (at least start/end) per entry as list of points
  - Additional data as properties of points (airspeed, altitude, ...)
- entries sorted by time descending
- filename within plane folder is timestamp
- tacview import file stored side-by-side to logbook file (needed for reimport if more fields beeing added)

## UI

- separate module
- navigtation from plane
- list of all logbook entries with metadata
- selected entry gets diplayed on map
- summarized metadata like distance/duration will be displayed directly on plane
- Manual entry of start/end via map
- Distance gets calculates from start/end but can be overriden by user input
- automatic generation via tacview import

