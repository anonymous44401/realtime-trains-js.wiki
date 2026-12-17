# Documentation

## Contents

| Method                                                                                                   | Description                                                        |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [Introduction](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation#introduction)     | Introduction                                                       |
| [Get Departures](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation#get-departures) | Get the departures for a given station.                            |
| [Get Service](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation#get-service)       | Get the service information for a given service.                   |
| [Lookup](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation#lookup)                 | Find codes of a given location & find location(s) of a given code. |

## Introduction

Welcome to the `realtime-trains-js` documentation page! Documentation is updated regularly to keep you up to date with everything.

As stated on the home page, the wiki gets updated with changes in beta versions, however none of these changes are in a stable version yet. New changes on this page are clearly marked with `[BETA]`.

Due to the web-orientated nature of `realtime-trains-js`, it uses asynchronous programming. Please ensure you're using `await` before all requests, or you'll receive a pending promise instead of the data you requested. Examples across the wiki will show this implementation too.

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
  - Default `false` | Enables detailed mode when available in the namespace. Will also enable internal times to be displayed. This functionality may be limited by your authorisation token.
- `raw` (a boolean) - like "true" or "false"
  - Default `false` | Enables `raw` mode, where all data is returned as a raw JSON instead of organised into objects.

A `tiploc` must be provided. An `InvalidTIPLOCProvided` error will be thrown if you don't provide one. All other arguments are optional. If left blank, filters will not be applied, and the rows will default to the number of rows returned by the API. See below for additional information about dates and times.

> [!TIP]
>
> In the `tiploc`, `filterTo` and `filterFrom` fields, station CRS _(Computer Reservation System)_ codes **can** be provided instead of a TIPLOC _(Timing Point Location Code)_.
>
> You can now use the [`Lookup` method](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation#lookup) to find TIPLOCs and CRS codes.

### Dates and Times

Providing different combinations of date and time parameters will alter the output. The four date/time arguments are as follows:

- `date` (The date you want to request services from)
- `time` (The time you want to request services from)
- `dateTo` (The date you want to request services up until)
- `timeTo` (The time you want to request services up until)

The time you provide must either be in the form `HH:MM:SS` or `HHMMSS`. For example, `13:30:30` or `133030`. Any other format will throw and error.

History and time constraints are defined by your API key. You can find these restrictions on the [API Portal](https://api-portal.rtt.io/welcome/).

#### Dates

Providing only a `date` will return all departures and arrivals from 00:00:00 to 23:59:00 on that day.

```js
// Will return departures and arrivals from 00:00:00 until 23:59:00 on 2027-01-01
await rtt.getDepartures("KNGX", "", "", "2027-01-01");
```

Providing only a `dateTo` will return all departures and arrivals from now until to 00:00:00 on that day.

```js
// If this was run on 2027-01-01, it will return departures and arrivals from now until 00:00:00 on 2027-01-02
await rtt.getDepartures("KNGX", "", "", "", "2027-01-02");
```

Providing a `date` and a `dateTo` will return all departures and arrivals from 00:00:00 on the first date until to 00:00:00 on the second date.

```js
// Will return departures and arrivals from 00:00:00 on 2027-01-01 until 00:00:00 on 2027-01-02
await rtt.getDepartures("KNGX", "", "", "2027-01-01", "2027-01-02");
```

However, when providing s `date` and `dateTo` that are equal, it will return all departures and arrivals from 00:00:00 until to 23:59:00 on that date.

```js
// Will return departures and arrivals from 00:00:00 until 23:59:00 on 2027-01-01.
await rtt.getDepartures("KNGX", "", "", "2027-01-01", "2027-01-01");
```

#### Times

Providing only a `time` will return all departures and arrivals from that time (today) until 4 hours from that time.

```js
// Will return departures and arrivals from 10:00:00 today until 14:00:00.
await rtt.getDepartures("KNGX", "", "", "", "", "", "10:00:00");

// This will also work with departures across multiple days
// Will return departures and arrivals from 23:00:00 today until 03:00:00 tomorrow morning.
await rtt.getDepartures("KNGX", "", "", "", "", "", "23:00:00");
```

Providing only a `timeTo` will return all departures and arrivals from now until to 00:00:00 on that day.

```js
// Will return departures and arrivals from now until 18:00:00
await rtt.getDepartures("KNGX", "", "", "", "", "", "", "18:00:00");
```

Providing a `time` and a `timeTo` will return all departures and arrivals from 00:00:00 on the first date until to 00:00:00 on the second date.

```js
// Will return departures and arrivals from 15:00:00 until 18:00:00 today
await rtt.getDepartures("KNGX", "", "", "", "", "", "15:00:00", "18:00:00");

// This implementation doesn't work since realtime-trains-js
// doesn't recognise that the time is on a different date to timeTo
await rtt.getDepartures("KNGX", "", "", "", "", "", "23:00:00", "03:00:00");

// Instead, you can do this
await rtt.getDepartures(
  "KNGX",
  "",
  "",
  "",
  "2027-01-02",
  "",
  "23:00:00",
  "03:00:00",
); // This works
```

### Using Objects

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

To get the terminus of each service, the following code can be implemented.

```js
const departures = await rtt.getDepartures("KNGX", "STEVNGE");

console.log(`Departures for ${departures.location}:\n`);

departures.board.forEach((service) => {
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

## Get Service

The `get_service` method returns the service information for the specified service.

You can provide up to 4 parameters for this method.

- `service_UID` (a string) - like "G54072"
- `date` (a string) - like "2024-11-16"
- `detailed` (a boolean) - like "true" or "false"
  - Default `false` | Enables detailed mode when available in the namespace. Will also enable internal times to be displayed. This functionality may be limited by your authorisation token.
- `raw` (a boolean) - like "true" or "false"
  - Default `false` | Enables `raw` mode, where all data is returned as a raw JSON instead of organised into objects.

A `serviceUID` must be provided. An `InvalidUIDProvided` error will be thrown if you don't provide one. All other arguments are optional. If left blank, the date will default to today.

History and time constraints are defined by your API key. You can find these restrictions on the [API Portal](https://api-portal.rtt.io/welcome/).

Here is one request you could provide:

```js
await rtt.getService("G54072", "2024-11-16", false, false);
```

This request will return the service information for G54072 on 16-11-2024, with detailed and raw disabled.

### Using Objects

Each request you make will return an object, with the following attributes:

- **.serviceUID** - _The Unique ID of the service_
- **.operator** - _The operator of the service_
- **.origin** - _The origin of the service_
- **.destination** - _The destination of the service_
- **.callingPoints** - _A list of calling point objects._
  - **.stopName** - _The name of this stop_
  - **.scheduledArrival** - _The arrival time of the service according to the timetable_
  - **.expectedArrival** - _The expected arrival time of the service_
  - **.platform** - _The platform the service will depart from_
  - **.line** - _The line the train will be taking_ (May be limited by your authorisation token)
  - **.scheduledDeparture** - _The departure time of the service according to the timetable_
  - **.expectedDeparture** - _The expected departure time of the service_
  - **.scheduledPass** - _The passing time of the service according to the timetable_ (May be limited by your authorisation token)
  - **.expectedPass** - _The expected passing time of the service_ (May be limited by your authorisation token)
  - **.coaches** - _The number of coaches the service has at that stop_
- **.startTime** - _The start time of the service according to the timetable_
- **.endTime** - _The end time of the service according to the timetable_
- **.coaches** - _The number of coaches the service has at the end of the service_

To get the calling points of each service, the following code can be implemented:

```js
const service = await get_service("W23502");

console.log(`Service: ${service.serviceUID}\n`);

service.callingPoints.foreach((stop) => {
  console.log(`${stop.stopName}: ${stop.expectedArrival}`);
});
```

And here's the example output for the above code:

```
Service: W23502

Cambridge:
Foxton: 07:05
Shepreth: 07:08
Meldreth: 07:11
Royston: 07:16
Ashwell & Morden: 07:21
Baldock: 07:26
Letchworth: 07:29
Hitchin: 07:33
Stevenage: 07:39
Knebworth: 07:43
Welwyn North: 07:46
Welwyn Garden City: 07:50
Hatfield: 07:55
Potters Bar: 08:00
Alexandra Palace: 08:09
Finsbury Park: 08:14
London Kings Cross: 08:22
```

---

## Lookup

`lookup` allows you to find the CRS codes and TIPLOCs of a given location as well as find the location(s) of a given CRS code or TIPLOC.

You can provide up to 3 parameters for the `lookup` method.

- `location` (a string) - like "London Kings Cross"
- `code` (a string) - like "KNGX" or "KGX"
- `raw` (a boolean) - like "true" or "false"
  - Default `false` | Enables `raw` mode, where all data is returned as a raw JSON instead of organised into objects.

When using `raw` with the `lookup` method, you'll get a raw JSON of all locations. If you enable `raw`, you can provide a `code` or `location`, but these will be ignored. It is recommended that you don't provide a `code` or `location`. Valid implementations are shown below.

```js
// Returns a raw JSON of all locations
await rtt.lookup();

// Returns a raw JSON of all locations
await rtt.lookup(null, null, true);
```

To get the code of a provided location (called location lookup), you can provide a `location` parameter. Location lookup looks for any matches (partial or full) in the data from the API. If you set your `location` to `"London"`, you'll get all stations that have `"London"` in them.

```js
// Gets codes for London Kings Cross
await rtt.lookup("London Kings Cross");

// Gets codes for stations in London
await rtt.lookup("London");
```

To get the location of a provided code (called code lookup), you can provide a `code` parameter. Code lookup looks for exact matches in the data from the API. If you set your `code` to `"KNGX"`, you'll get all stations that have a code of `"KNGX"`.

```js
await rtt.lookup(null, "KNGX");
```

To find out if a location and code match (called lookup check), you can provide a `location` and a `code`. As with code lookup, lookup check looks for exact matches in the data from the API. If you set your `location` to `"London Kings Cross"`, `realtime-trains-js` will look for all stations called `"London Kings Cross"`. Lookup check will return a boolean (`true` or `false`) to denote whether the code is for that location.

```js
await rtt.lookup("London Kings Cross", "KNGX"); // Returns true - exact match

await rtt.lookup("London", "KNGX"); // Returns false - not an exact match
```
