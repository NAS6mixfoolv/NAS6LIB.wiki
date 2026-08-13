---

# N6LDate: High-Precision Calendar Calculation Class
[Back to Table of contents](Home#table-of-contents)  

N6LDate is a **high-precision, feature-rich calendar calculation class** that extends the standard JavaScript `Date` object. Key features include:

- **Support for calendar changes** (Gregorian/Julian) specific to different countries
- Mutual conversion between **JD (Julian Day)** and **MJD**
- Mutual conversion with **UNIX time** (seconds / milliseconds)
- Support for **region-specific day-of-week and month names**
- **Polymorphic constructor** (supports 7+ input formats)
- **Calendar normalization** via `normalize()`
- Precision suitable for orbital calculations and astronomical applications

---

## Class Overview

```js
const dt = new N6LDate().normalize();
```

N6LDate uses a **two-stage initialization model**:

1. **constructor**
Sets values ??only (does not guarantee calendar consistency)
2. **normalize()**
Handles calendar changes, month-length adjustments, day-of-week calculations, UNIX recalculation, etc.

---

## Constructor Specifications

### Supported Input Formats

| Input Format | Example | Description |
|---------|-----|------|
| **No arguments** | `new N6LDate()` | Current time (Date-compatible) |
| **N6LDate instance** | `new N6LDate(dt)` | Exact copy |
| **Date object** | `new N6LDate(new Date())` | Convert from Date |
| **String** | `new N6LDate("2030-09-15T12:00:00Z")` | Date.parse() compatible |
| **UNIX milliseconds** | `new N6LDate(Date.now())` | UNIX ms → JD → Calendar |
| **Year, Month, Day** | `new N6LDate(2030,9,15)` | Set calendar values ??directly |
| **Y, M, D, h, m, s, ms** | `new N6LDate(2030,9,15,12,34,56,789)` | Fractional values ??adjusted via `normalize()` |

---

## normalize()

An essential process to ensure calendar consistency.

- Month length adjustment
- Year length adjustment
- Calendar reform (ReformTable) application
- Day-of-week calculation
- UNIX time recalculation
- JD / MJD recalculation

```js
const dt = new N6LDate(2030,9,15,12).normalize();
```

---

## Regional Settings (Days of the Week / Month Names)

N6LDate switches the names of days of the week and months based on the region code.

Example:

```js
dt.regionW = "JP"; // Japanese day names
dt.region  = "JP"; // Japanese calendar reform
```

Supported regions: JP / EN / FR / DE / ES / IT / PT / RU / GR / … (many others)

---

## Calendar Reform (ReformTable)
[Back to Table of contents](Home#table-of-contents)  

Stores the transition dates from the Julian calendar to the Gregorian calendar, which vary by country.

Example (Japan):

```
1582-10-04 → 1582-10-15 (10-day gap)
```

Automatically applied during `normalize()`. ---

## JD / MJD

### toJD()

```js
const jd = dt.toJD();
```

### fromJD()

```js
dt.fromJD(jd).normalize();
```

---

## UNIX Time (Seconds / Milliseconds)

### Seconds Version (Standard)

```js
toUNIX()      // UNIX seconds
fromUNIX(sec) // UNIX seconds → Calendar date
```

### Milliseconds Version (Compatible with Date.getTime())

```js
toUNIXms()      // UNIX milliseconds
fromUNIXms(ms)  // UNIX milliseconds → Calendar date
```

---

## Formatted Output (toString)
[Back to Table of contents](Home#table-of-contents)  

### Format Constants

```js
static get N6LDATE_FMT_DEFAULT()  { return 0; }  // Local format (Date + Day of Week + Time)
static get N6LDATE_FMT_FULL()     { return 1; }  // Local format (Date + Time + Day of Week)
static get N6LDATE_FMT_NW()       { return 2; }  // Local format (Date + Time, no Day of Week)

static get N6LDATE_FMT_DATE()     { return 3; }  // Local format (Date + Day of Week)
static get N6LDATE_FMT_DATE_NW()  { return 4; }  // Local format (Date, no Day of Week)

static get N6LDATE_FMT_ISO()      { return 5; }  // ISO format (YYYY-MM-DD(Day) T hh:mm:ss.SSS Z)
static get N6LDATE_FMT_ISO_W()    { return 6; }  // ISO format (YYYY-MM-DD T hh:mm:ss.SSS Z + Day of Week)
static get N6LDATE_FMT_ISO_NW()   { return 7; }  // ISO format (YYYY-MM-DD T hh:mm:ss.SSS Z)

static get N6LDATE_FMT_ISO_D()    { return
``` 8; }  // ISO format (YYYY-MM-DD + day of week)
static get N6LDATE_FMT_ISO_D_NW() { return 9; }  // ISO format (YYYY-MM-DD)
```

### Usage Example

```js
dt.toString(N6LDate.N6LDATE_FMT_ISO);
```

---

## Custom Format (format)

### Format Specifiers

```js
var pad = (n, len = 2) => String(n).padStart(len, '0');

const map = {
"YYYY": year,
"YY": String(year).slice(-2),
"MMMM": monthName,
"MMM": monthName.slice(0,3),
"MM": pad(month),
"M": month,
"DD": pad(day),
"D": day,
"hh": pad(hour),
"h": hour,
"HH": pad(hour),
"mm": pad(minute),
"m": minute,
"ss": pad(second),
"s": second,
"SSS": pad(ms,3),
"A": ampm,
"W": weekStr
};
```

### Usage Example

```js
dt.format("YYYY-MM-DD hh:mm:ss.SSS (W)")
```

---

## Usage Examples (Summary)
[Back to Table of contents](Home#table-of-contents)  

```js
const dt = new N6LDate(2030,9,15,12).normalize();
const target = new N6LDate(2060,9,15,12).normalize();

console.log(dt.toString());                        // Local format
console.log(dt.toUNIX());                          // UNIX seconds
console.log(dt.toUNIXms());                        // UNIX milliseconds
console.log(dt.toJD());                            // JD
console.log(dt.toString(N6LDate.N6LDATE_FMT_ISO)); // ISO format
console.log(dt.adjustCalendar(1).toString());      // Adjust by adding 1 day
console.log(dt.addDays(-1.25).toString());         // Add -1.25 days
console.log(dt.diffDays(target));                  // Difference in days
```

---

### List of Member Functions
[Back to Table of contents](Home#table-of-contents)  

<details>
//Programmed by NAS6<br>
//date.js<br>
<br>
class N6LDate {<br>
<br>
//Always append .normalize(), e.g., var dt = new N6LDate().normalize();<br>
constructor(ya, ma, da, ho, mo, so, ms, region = "DEFAULT", regionW = "DEFAULT")<br>
//Clone<br>
clone()<br>
tempPDays(val)<br>
adjustTime(val)<br>
<br>
//Get total days in Julian calendar (includes potential errors)<br>
//For accurate elapsed days, retrieve N6LDate.pastday or N6LDate.ms after calling normalize() or adjustCalendar()<br>
julianDayRaw(val, flg = false)<br>
//Get total days in Gregorian calendar (includes potential errors)<br>
//For accurate elapsed days, retrieve N6LDate.pastday or N6LDate.ms after calling normalize() or adjustCalendar()<br>
gregorianDayRaw(val, flg = false)<br>
//Get total days (automatic handling of Julian/Gregorian calendars; includes potential errors)<br>
//For accurate elapsed days, retrieve N6LDate.pastday or N6LDate.ms after calling normalize() or adjustCalendar()<br>
calendarToDay(val, flg = false)<br>
<br>
//Convert to previous day<br>
suboneday(val)<br>
//Parse date<br>
parseDate(str)<br>
<br>
//Get week<br>
getWeek()<br>
//Get total milliseconds / tick time (Epoch: 1/1/1 0:0:0.000)<br>
getMS()<br>
//Get total days (Epoch: 1/1/1 0:0:0.000)<br>
getPDays()<br>
//Get time<br>
getTime()<br>
//Week number<br>
getWeekNumber()<br>
<br>
//ISO Week Date (ISO 8601)<br>
getISOWeekDate()<br>
//ISO 8601 Time Duration (duration notation)<br>
getISOTimeDuration(target)<br>
// Calendar reform information<br>
getReformInfo(region = "GB", lng = "DEFAULT")<br>
<br>
// Julian/Gregorian calendar reform<br>
afterGregorian(val)<br>
// Check if the current year is a leap year<br>
isLeap(val, flg = true)<br>
// Check if it is the end of the month<br>
isMonthEnd(val)<br>
// Get the end of the month<br>
getMonthEnd(val, flg = true)<br>
// Get cumulative leap years<br>
getLeap(val)<br>
<br>
// Includes modification of 'this'<br>
SetVal(val)<br>
<br>
// Generate a Gregorian date object from a cumulative day count<br>
gregorianDayToDate(targetDay, flg = true)<br>
// Julian calendar addition (generate a Julian date object from a cumulative day count)<br>
julianDayToDate(targetDay, flg = false)<br>
// Date adjustment (automatic handling for Julian/Gregorian calendars)<br>
adjustCalendar(rh = null)<br>
// [!!!Cumulative milliseconds!!!][Date/Time/Week] Normalization<br>
// Includes modification of 'this'<br>
// Normalize the object's date and time (safe implementation avoiding recursion)<br>
normalize()<br>
<br>
// Get difference in milliseconds (this - target)<br>
diffMS(target)<br>
// Get difference in days (this - target)<br>
diffDays(target)<br>
// Get difference structure (this - target)<br>
diffDuration(target)<br>
<br>
// Comparison operations<br>
isBefore(target)<br>
isAfter(target)<br>
isEqual(target, eps = 1e-6)<br>
<br>
// N6LDate standard format constants<br>
// Used as preset specifiers for toString(fmtsw)<br>
static get N6LDATE_FMT_DEFAULT()  { return 0; }  // "2026/07/29(Wed) 04:55:04.123"<br>
static get N6LDATE_FMT_FULL()     { return 1; }  // "2026/07/29 04:55:04.123 (Wed)"<br>
static static get N6LDATE_FMT_NW()       { return 2; }  // "2026/07/29 04:55:04.123"<br>
static get N6LDATE_FMT_DATE()     { return 3; }  // "2026/07/29(Wed)"<br>
static get N6LDATE_FMT_DATE_NW()  { return 4; }  // "2026/07/29"<br>
static get N6LDATE_FMT_ISO()      { return 5; }  // "2026-07-29(Wed) T 04:55:04.123 Z"<br>
static get N6LDATE_FMT_ISO_W()    { return 6; }  // "2026-07-29 T 04:55:04.123 Z (Wed)"<br>
static get N6LDATE_FMT_ISO_NW()   { return 7; }  // "2026-07-29 T 04:55:04.123 Z"<br>
static get N6LDATE_FMT_ISO_D()    { return 8; }  // "2026-07-29(Wed)"<br>
static get N6LDATE_FMT_ISO_D_NW() { return 9; }  // "2026-07-29"<br>
<br>
// Formatted output (e.g., "2026/07/29 04:55:04 Wed")<br>
toString(fmtsw = 0)<br>
// Custom format output<br>
// e.g., date.format("YYYY-MM-DD hh:mm:ss.SSS (W)")<br>
format(pattern)<br>
<br>
// Date object output<br>
toDate()<br>
// Temporal object output<br>
toTemporal()<br>
// Create with current date and time<br>
Now()<br>
<br>
// Julian Day<br>
toJD()<br>
fromJD(rh)<br>
// Modified Julian Day<br>
toMJD()<br>
fromMJD(rh)<br>
// Unix time (seconds)<br>
toUNIX()<br>
fromUNIX(rh)<br>
// Unix time (milliseconds)<br>
toUNIXms()<br>
fromUNIXms(rh)<br>
<br>
// Serialization<br>
//const dt = new N6LDate(2030, 9, 15, 12, 34, 56, 789).normalize();<br>
//dt.region = "JP";<br>
//const json = JSON.stringify(dt);          // toJSON is called automatically<br>
// → {"year":2030,"month":9,"day":15,...}<br>
//const restored = N6LDate.fromJSON(JSON.parse(json));<br>
//console.log(restored.toString());         // 2030/09/15(Sun) 12:34:56.789<br>
toJSON()<br>
static fromJSON(json)<br> 
startOf(unit) <br>
endOf(unit)<br>
<br> 
// Various addition methods // Simply calls adjustCalendar with the argument treated as elapsed days (including fractions)<br>
addYears(rh)<br>
addMonths(rh)<br>
addDays(rh)<br>
addHours(rh)<br>
addMinutes(rh)<br>
addSeconds(rh)<br>
addMSs(rh)<br>
}<br>
<br>
</details>

---

## License
License: GPL-3.0
---

[Back to Table of contents](Home#table-of-contents)  
[Back to NAS6LIB Repository [Links outside the wiki]](https://github.com/NAS6mixfoolv/NAS6LIB/)  
