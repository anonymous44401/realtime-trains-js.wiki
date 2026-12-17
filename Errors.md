# Errors

When running **realtime-trains-js**, you might run into some errors. Here is a list of errors you might encounter and how to fix them.

## Contents

| Errors                                                                                                                      |
| --------------------------------------------------------------------------------------------------------------------------- |
| [API Response Error](https://github.com/anonymous44401/realtime-trains-js/wiki/Errors#api-response-error)                   |
| [Authentication Error](https://github.com/anonymous44401/realtime-trains-js/wiki/Errors#authentication-error)               |
| [Invalid Date Provided](https://github.com/anonymous44401/realtime-trains-js/wiki/Errors#invalid-date-provided)             |
| [Invalid Date Range Provided](https://github.com/anonymous44401/realtime-trains-js/wiki/Errors#invalid-date-range-provided) |
| [Invalid Time Provided](https://github.com/anonymous44401/realtime-trains-js/wiki/Errors#invalid-time-provided)             |
| [Invalid TIPLOC Provided](https://github.com/anonymous44401/realtime-trains-js/wiki/Errors#invalid-tiploc-provided)         |
| [Invalid UID Provided](https://github.com/anonymous44401/realtime-trains-js/wiki/Errors#invalid-uid-provided)               |
| [No Data Found](https://github.com/anonymous44401/realtime-trains-js/wiki/Errors#no-data-found)                             |

## API Response Error

```
realtime-trains-js error:
API response error: {message} # Will explain what the error is
```

This error means that there's been a problem on the API side, or realtime-trains-js tried to get non-existent data. Double check your spelling and the data you requested. If this problem persists, [report an issue](https://github.com/anonymous44401/realtime-trains-js/issues) with realtime-trains-js on GitHub.

If the error code starts with a 4, double check the parameters you provided. If it starts with a 5, there's been a problem on the API side.

Make sure you read the [documentation](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation) if you're unsure.

## Authentication Error

```
realtime-trains-js error:
API authentication failed. Check your credentials and try again.
Request token provided isn't valid.
```

This error means that you didn't pass in a valid request token when you initialised the library. Make sure you've copied the correct request token from the [API portal](https://api-portal.rtt.io/welcome/). Make sure you read the [setup guide](https://github.com/anonymous44401/realtime-trains-js/wiki/Setup) before running your code.

If your request token is invalid, you'll have to contact Realtime Trains Support.

If this problem persists and you have correctly followed the setup guide and your request token isn't invalid, [report an issue](https://github.com/anonymous44401/realtime-trains-js/issues) with realtime-trains-js on GitHub.

## Invalid Date Provided

```
realtime-trains-js error:
The date you provided didn't meet the requirements or fall into a valid range.
Given: "{invalidItem}"
Expected: YYYY-MM-DD format (like "2026-02-26").
```

This error means that the date you provided was not valid. Your date should be provided in the form YYYY-MM-DD.

Make sure you read the [documentation](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation) if you're unsure.

## Invalid Date Range Provided

```
realtime-trains-js error:
The dates and/or times you provided didn't meet the requirements or fall into a valid range.
"{from}" should be before "{to}".
```

This error means that the dates and times you provided as parameters were not valid. Your date and time should be before your dateTo and timeTo.

Make sure you read the [documentation](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation) if you're unsure.

## Invalid Time Provided

```
realtime-trains-js error:
The time you provided didn't meet the requirements or fall into a valid range.
Given: "{invalidItem}"
Expected: HHMM or HH:MM format (like "180000" or "18:00:00").
```

This error means that the time you provided was not valid. Your time should be provided in the form HHMMSS or HH:MM:SS.

Make sure you read the [documentation](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation) if you're unsure.

## Invalid TIPLOC Provided

```
realtime-trains-js error:
The TIPLOC you provided didn't meet the requirements or fall into a valid range.
Given: "{invalidItem}"
Expected: A string with length 3-7 characters (like "KNGX" or "CLPHMJN").
Use the lookup feature to find TIPLOCs.
```

This error means that the TIPLOC you provided was not valid. Your TIPLOC should have between 3 and 7 characters.

Make sure you read the [documentation](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation) if you're unsure.

## Invalid UID Provided

```
realtime-trains-js error:
The Service UID you provided didn't meet the requirements or fall into a valid range.
Given: "{invalidItem}"
Expected: A string with 5 digits, preceded with a capital letter in most cases. (like "A12345" or "12345").
```

This error means that the Service UID you entered was not valid. The Service UID should be a 5- or 6-character string and should start with one letter - in most cases (not case-sensitive). A TIPLOC always has five integers. For example: G54072 or 99660. The package will return the error shown above if you provide the headcode (eg 9J35). Due to API limitations, Service UIDs must be provided instead.

Make sure you read the [documentation](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation) if you're unsure.

## No Data Found

```
realtime-trains-js error:
No data found for the request made. Please check your parameters and try again.
```

This error means that the API didn't provide any data for the parameters you used. Try checking your spelling and double check the data you provided.

Make sure you read the [documentation](https://github.com/anonymous44401/realtime-trains-js/wiki/Documentation) if you're unsure.
