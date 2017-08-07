The new info window features a timeline showing daily events such as: special events, battlegrounds jackpot times, guild bams or custom events. Events displayed here can be configured by editing the `/resources/config/events/events-[region].xml` file.

When TCC is started, a new default file will be created if none is found and it will look as the following:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Events>
  <EventGroup name="Example event group">
    <Event name="Example Event" days="*" start="12" end="15" color="ff5566" />
    <Event name="Example event 2" days="*" start="16" duration="3" color="ff5566" />
  </EventGroup>
</Events>
```
Events are grouped in an EventGroup. Each EventGroup will have its own line and all the events will be placed on it.
More events can be defined using specific attributes:
- **name** (required): the event name showed when hovering an event bar
- **days** (required): day of the week in which the event will be displayed. It must be written in english with initial letter in uppercase (Wednesday, Monday). Multiple days can be specified like: `days="Friday,Saturday"` (don't add any space). The value `*` means that the event will be displayed every day.
- **start** (required): the hour (using 24h time format) at which the event starts
- **duration**: the duration (in hours) of the event. If `duration="0"`, the event will just be displayed as a dot placed on the **start** time.
- **end**: the hour (using 24h time format) at which the event ends;
- **color**: the color of the event bar in RRGGBB hex format (to find hex color values you can simply [google 'color picker'](https://www.google.it/search?q=color+picker&oq=color+picker&aqs=chrome.0.35i39j0l5.3219j0j7&sourceid=chrome&ie=UTF-8))

**Note:** if both **duration** and **end** are present, only **duration** will be used. If none of them is present, the event will have 0 duration, meaning it will just be displayed as a dot placed on the **start** time.

**Note 2:** this system may be subject to variations, since there will be way to receive live updates for events (for example to check if a guild bam did spawn or not). This means that the event file could require modifications in order to work properly. If that happens, I'll update this page and warn about it in the release notes.