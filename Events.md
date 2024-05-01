Events are added to the calenderer and have a basic page when clicked.

## Template 

```
---
layout: event
title:  "A really cool event"
event_date:   2022-11-22 18:00
event_date_end:   2022-11-22 19:00
location: A really cool place, 60-61 St Mary St, Cardiff, CF10 1FE
location_map: https://www.google.com/maps/place/60-61+St+Mary+St,+Cardiff+CF10+1FE/@51.4771216,-3.1767629,17z/data=!3m1!4b1!4m5!3m4!1s0x486e1cb3de3af4bd:0x5beb46012953d13b!8m2!3d51.4771216!4d-3.1767629
type: social
---
Join us for a really cool event. Free food may be provided

```

### Parameters
* `layout` (required): Page layout. Options: `event`
* `title` (required): Title of event
* `event_date` (required): Date of event in the format YYYY-MM-DD hh:mm
* `event_date_end`: Date of event in the format YYYY-MM-DD hh:mm. If the end date / time is not provided then only the start date / time will be displayed.
* `location` (required): Location of the event
* `location_map` (required): Link to the event location (e.g. google maps link)
* `type` (required): Event type. This specifies the colour on the calendar (talk: orange, social: green, other: blue)