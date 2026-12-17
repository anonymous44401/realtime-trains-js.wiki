# Documentation

## Contents 

| Method                                                                                                             | Description                                                        |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| [Get Departures](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation#get-departures)           | Get the departures for a given station.                            |
| [Get Service](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation#get-service)                 | Get the service information for a given service.                   |
| [Lookup](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation#lookup)                           | Find codes of a given location & find location(s) of a given code. |

## Get Departures

The `getDepartures()` method returns an object of the departures and arrivals for the station you specified.

You can provide up to 8 parameters for this method.

- `tiploc` (a string) - like "KNGX"
    - TIPLOC (Timing Point Location Code) or CRS (Computer Reservation System) code  
- `filterFrom` (a string) - like "STEVNGE"
    - TIPLOC (Timing Point Location Code) or CRS (Computer Reservation System) code  
- `filterTo` (a string) - like "STEVNGE"
    - TIPLOC (Timing Point Location Code) or CRS (Computer Reservation System) code  
- `date` (a string) - like "2024-11-16"
- `dateTo` (a string) - like "2024-11-16"
- `rows` (an integer) - like 15
    - Maximum number of rows you'd like from the API (ignored if using `raw` mode)
- `time` (a string) - like "1250" or "12:50"
- `timeTo` (a string) - like "1250" or "12:50"
- `timeTolerance` (a boolean) - like "true" or "false"
    - This adjusts the time_from value slightly earlier based on the time window time in minutes. This functionality may be limited by your authorisation token.
- `detailed` (a boolean) - like "true" or "false"
    - Enables detailed mode when available in the namespace. Will also enable internal times to be displayed. This functionality may be limited by your authorisation token.
- `raw` (a boolean) - like "true" or "false"
    - Enables `raw` mode, where all data is returned as a raw JSON instead of organised into objects.

A `tiploc` must be provided. An `InvalidTIPLOCProvided` error will be thrown if you don't provide one. All other arguments are optional. If left blank, filters will not be applied, and the rows will default to the number of rows returned by the API. See below for additional information about dates and times.

> [!TIP]
>
> In the `tiploc`, `filterTo` and `filterFrom` fields, station CRS _(Computer Reservation System)_ codes **can** be provided instead of a TIPLOC _(Timing Point Location Code)_.
>
> You can now use the [`Lookup` method](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation#lookup) to find TIPLOCs and CRS codes.

#### Dates and Times

Providing different combinations of date and time parameters will alter the output. The four date/time arguments are as follows:

- `date` (The date you want to request services from)
- `time` (The time you want to request services from)
- `dateTo` (The date you want to request services up until)
- `timeTo` (The time you want to request services up until)

The time you provide must either be in the form `HH:MM:SS` or `HHMMSS`. For example, `13:30:30` or `133030`. Any other format will throw and error.

History and time constraints are defined by your API key. You can find these restrictions on the [API Portal](https://api-portal.rtt.io/welcome/).

##### Dates

Providing only a `date` will return all departures and arrivals from 00:00:00 to 23:59:00 on that day. 

```js

// Will return departures and arrivals from 00:00:00 until 23:59:00 on 2027-01-01
rtt.getDepartures("KNGX", "", "", "2027-01-01");

```

Providing only a `dateTo` will return all departures and arrivals from now until to 00:00:00 on that day. 

```js

// If this was run on 2027-01-01, it will return departures and arrivals from now until 00:00:00 on 2027-01-02
rtt.getDepartures("KNGX", "", "", "", "2027-01-02");

```

Providing a `date` and a `dateTo` will return all departures and arrivals from 00:00:00 on the first date until to 00:00:00 on the second date. 

```js

// Will return departures and arrivals from 00:00:00 on 2027-01-01 until 00:00:00 on 2027-01-02
rtt.getDepartures("KNGX", "", "", "2027-01-01", "2027-01-02");

```

However, when providing s `date` and `dateTo` that are equal, it will return all departures and arrivals from 00:00:00 until to 23:59:00 on that date.

```js

// Will return departures and arrivals from 00:00:00 until 23:59:00 on 2027-01-01.
rtt.getDepartures("KNGX", "", "", "2027-01-01", "2027-01-01");

```


##### Times

Providing only a `time` will return all departures and arrivals from that time (today) until 4 hours from that time. 

```js

// Will return departures and arrivals from 10:00:00 today until 14:00:00.
rtt.getDepartures("KNGX", "", "", "", "", "", "10:00:00");

// This will also work with departures across multiple days
// Will return departures and arrivals from 23:00:00 today until 03:00:00 tomorrow morning.
rtt.getDepartures("KNGX", "", "", "", "", "", "23:00:00");

```

Providing only a `timeTo` will return all departures and arrivals from now until to 00:00:00 on that day. 

```js

// Will return departures and arrivals from now until 18:00:00
rtt.getDepartures("KNGX", "", "", "", "", "", "", "18:00:00");

```

Providing a `time` and a `timeTo` will return all departures and arrivals from 00:00:00 on the first date until to 00:00:00 on the second date. 

```js

// Will return departures and arrivals from 15:00:00 until 18:00:00 today
rtt.getDepartures("KNGX", "", "", "", "", "", "15:00:00", "18:00:00");


// This implementation doesn't work since realtime-trains-js doesn't recognise that the time is on a different date to timeTo
rtt.getDepartures("KNGX", "", "", "", "", "", "23:00:00", "03:00:00"); // Throws an error

// Instead, you can do this
rtt.getDepartures("KNGX", "", "", "", "2027-01-02", "", "23:00:00", "03:00:00"); // This works

```

#### Using Objects

Each request you make will return an object, with the following attributes:

- **.location** - _The requested location_
- **.board** - _The contents of the departure board_
  - **.scheduledArrival** - _The arrival time of the service according to the timetable_
  - **.scheduledDeparture** - _The departure time of the service according to the timetable_
  - **.platform** - _The platform the service will depart from_  
  - **.scheduledPass** - _The passing time of the service according to the timetable_ (May be limited by your authorisation token)
  - **.expectedPass** - _The expected passing time of the service_ (May be limited by your authorisation token)
  - **.expectedArrival** - _The expected arrival time of the service_
  - **.expectedDeparture** - _The expected departure time of the service_
  - **.coaches** - _The number of coaches the service has_
  - **.terminus** - _The terminus of the service_
  - **.origin** - _The origin of the service_
  - **.serviceUID** - _The Unique ID of the service_

For example, to get the terminus of each service, the following code can be implemented.

```js

const departures = rtt.getDepartures("KNGX", "STEVNGE");

console.log(`Departures for ${departures.location}:\n`);

departures.board.forEach(service => {
    console.log(service.terminus);
});

```

And here's the example output for the above code.

```
Departures for London Kings Cross:

Cambridge
Lincoln Central
Cambridge
Leeds
Cambridge
York
Cambridge
Harrogate
Cambridge
Lincoln Central
Cambridge
Bradford Forster Square
Cambridge
Peterborough
Cambridge
Harrogate
```

---