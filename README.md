# Timestamp Microservice

A simple Node.js + Express API project for [freeCodeCamp](https://www.freecodecamp.org/learn/back-end-development-and-apis/back-end-development-and-apis-projects/timestamp-microservice).

This microservice returns JSON with both **Unix** and **UTC** timestamps based on the input date.  
- `GET /api/:date?` → Returns timestamp info for a given date string or Unix timestamp.  
- If no date is provided, it returns the current time.  
- If the date is invalid, it returns `{ "error": "Invalid Date" }`.

---

### Example Usage

```
/api/2015-12-25
/api/1451001600000
/api
```


### Example Output
```
{"unix": 1451001600000, "utc": "Fri, 25 Dec 2015 00:00:00 GMT"}
```