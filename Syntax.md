The CalendarFactory applies a list of modification instructions to a base date and returns an instance of a LocalDateTime.  Each modification is processed in the order it is given.  Each modification instruction follows a strict format.  There is no reasonable limit to the number of modification instructions that can be applied in a single call to the CalendarFactory.

<h2>Format</h2>

`<direction><quantity><unit>`

No spaces are allowed within a format.  And at least one space must be inserted between formats if more than one is used

(ex: `+1day =eday`).

<h2>List of all Modifications</h2>
*  [Direction](#dir)
  *   [`+` plus](#plus)
  *   [`-` minus](#minus)
  *   [`=` at](#at)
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
  *   [`hour`](#hour)
  *   [`minute`](#minute)
  *   [`second`](#second)
  *   [`millisecond`](#millisecond)
  *   [`nanosecond`](#nanosecond)
  *   [`time`](#time)

<h2 name="dir">Direction</h2>
<h3 name="plus">Plus</h3>
<h3 name="minus">Minus</h3>
<h3 name="at">At</h3>
<h3 name="greater">Greater</h3>
<h3 name="greaterorequal">Greater or equal</h3>
<h3 name="less">Less</h3>
<h3 name="lessorequal">less or Equal</h3>
<h2 name="qty">Qty</h2>
<h3 name="intqty">Integer</h3>
<h3 name="beginningof">Beginning Of</h3>
<h3 name="endingof">Ending Of</h3>
<h2 name="unit">Unit</h2>
<h3 name="year">Year</h3>
<h3 name="month">Month</h3>
<h3 name="day">Day</h3>
<h3 name="hour">Hour</h3>
<h3 name="minute">Minute</h3>
<h3 name="second">Second</h3>
<h3 name="millisecond">Millisecond</h3>
<h3 name="nanosecond">Nanosecond</h3>
<h3 name="time">Time</h3>

This is a special case unit that only allows 2 uses: `=BTime` and `=ETime` giving 0:0:0.0 and 23:59:59.999 respectively.

