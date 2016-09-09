The CalendarFactory applies a list of modification instructions to a base date and returns an instance of a LocalDateTime.  Each modification is processed in the order it is given and acts upon the result of the modifications up to that point.  For instance, if you set the day to 1 (`=1day`) and follow that with subtracting a day (`-1day`) you end up with the last day of the previous month.  Each modification instruction follows a strict format.  There is no reasonable limit to the number of modification instructions that can be applied in a single call to the CalendarFactory.

<h2>Format</h2>

`<direction><quantity><unit>`

No spaces are allowed within a format.  And at least one space must be inserted between formats if more than one is used

(ex: `+1day =eday`).

<h2>List of all Modifications</h2>
*  [Direction](#dir)
  *   Absolute Directions
      *   [`+` plus](#plus)
      *   [`-` minus](#minus)
      *   [`=` at](#at)
  *  [Relative Directions](#relative)
      *   [`>` greater](#greater)
      *   [`>=` greater or equal](#greaterorequal)
      *   [`<` less](#less)
      *   [`<=` less or equal](#lessorequal)
*  [Qty](#qty)
  *   [an `integer`](#intqty)
  *   [`B` beginning of](#beginningof)
  *   [`E` ending of](#endingof)
*  [Unit](#unit)
  *   [`year`](#year)
  *   [`month`](#month)
  *   [`day`](#day)
  *   [`dayOfWeek`](#dayOfWeek)
  *   [`hour`](#hour)
  *   [`minute`](#minute)
  *   [`second`](#second)
  *   [`millisecond`](#millisecond)
  *   [`nanosecond`](#nanosecond)
  *   [`time`](#time)

<h2 name="dir">Direction</h2>

The "direction" part of a modification pertains to the action of the command  The other two parts of a command are modifiers on the direction.  The direction indicates whether your intent is to decrease the date, increase the date, or set the date to something specific.

<h3 name="plus">Plus</h3>

Code = `+`.  
"Plus" will increase the date unit by the quantity. 

<h4>Valid Quantity</h4>
* [integer](*intqty)

<h4>Valid Units</h4>
* [year](#year)
* [month](#month)
* [day](#day)
* [hour](#hour)
* [minute](#minute)
* [second](#second)
* [nanosecond](#nanosecond)

<h3 name="minus">Minus</h3>

Code = `-`.  
"Minus" will decrease the date unit by the quantity. 

<h4>Valid Quantity</h4>
* [integer](*intqty)

<h4>Valid Units</h4>
* [year](#year)
* [month](#month)
* [day](#day)
* [hour](#hour)
* [minute](#minute)
* [second](#second)
* [nanosecond](#nanosecond)

<h3 name="at">At</h3>

Code = `=`.  
"At" will set an absolute value for the date unit to be the quantity. 

<h4>Valid Quantity</h4>
* [integer](*intqty)
* [B](*beginningof)
* [E](*endingof)

<h4>Valid Units</h4>
* [year](#year)
* [month](#month)
* [day](#day)
* [day of week](#dayOfWeek)
* [hour](#hour)
* [minute](#minute)
* [second](#second)
* [nanosecond](#nanosecond)
* [time](#time)  Only valid if the quantity = B or E.

<h3 name="relative">Relative Directions</h3>

A relative direction is similar to `=` in that it targets a specific date unit with a specific quatity.  However, in the case of the time units it sets all finer units to low values (zero or 1) or high values depending on the direction.

<h4 name="greater">Greater</h4>

Code = `>`.

<h4 name="greaterorequal">Greater or equal</h4>

Code = `>=`.

<h4 name="less">Less</h4>

Code = `<`.

<h4 name="lessorequal">less or Equal</h4>

Code = `<=`.

<h2 name="qty">Qty</h2>

<h3 name="intqty">Integer</h3>

Code = `any positive integer`

<h3 name="beginningof">Beginning Of</h3>

Code = `B`

<h3 name="endingof">Ending Of</h3>

Code = `E`

<h2 name="unit">Unit</h2>

The unit part of the modification command can be specified with any abbreviation of the `code` shown on each unit.  For instance, "month" can be specified as "m", "mo", "mon", "mont", and "month".  There are a couple of exceptions to this and will be detailed in the appropriate section.

<h3 name="year">Year</h3>

Code = `years`  
example: `-50y` means to subtract 50 years from the date.

<h3 name="month">Month</h3>

Code = `months`  
example: `=12m` means to set the month to December.

<h3 name="day">Day</h3>

Code = `days` or 'dayofmonth'  
example: `=1d` means to set the day of the month to be 1.

<h3 name="dayOfWeek">Day of Week</h3>

Code = `dow` without abbreviations.  Also code=`dayofweek` is valid.  
example: `=1dow` means to set the day to be Monday within the current week.

Monday is the first day of the week and Sunday is the last, the 7th day of the week.

<h3 name="hour">Hour</h3>

Code = `hours`  
example: `-6h` means to subtract 6 from the hour.

<h3 name="minute">Minute</h3>

Code = `minutes`.  The shortest abbreviation for minutes is `i` since "m" is for month.  Otherwise `mi` would be ok too.
example: `+5i` means to add 5 minutes to the time.  Another way to do this is `+5min`.

<h3 name="second">Second</h3>

Code = `seconds`
example: `=10s` means to set the seconds to 10.

<h3 name="millisecond">Millisecond</h3>

Code = `ms` without abbreviation ("m" would mean month).  
example: `=0ms` means to set the nanoseconds to 0.

Adjusting the number of milliseconds is a convenience for adjusting nanoseconds.  Java's new time classes store the value to nanoseconds.  If you change the milliseconds then the value you give will be multiplied by 1 million and forward to the nanosecond update routines.

<h3 name="nanosecond">Nanosecond</h3>

code = `nanoseconds`  
example: `=0n` means to set the nanoseconds to 0.

<h3 name="time">Time</h3>

code = 'time'

This is a special case unit that only allows 2 uses: `=BTime` and `=ETime` giving 0:0:0.0 and 23:59:59.999 respectively.

