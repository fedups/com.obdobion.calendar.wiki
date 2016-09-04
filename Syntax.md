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

<h2 id="dir">Direction</h2>
<h3 id="plus">Plus</h3>
<h3 id="minus">Minus</h3>
<h3 id="at">At</h3>
<h3 id="greater">Greater</h3>
<h3 id="greaterorequal">Greater or equal</h3>
<h3 id="less">Less</h3>
<h3 id="lessorequal">less or Equal</h3>
<h2 id="qty">Qty</h2>
<h3 id="intqty">Integer</h3>
<h3 id="beginningof">Beginning Of</h3>
<h3 id="endingof">Ending Of</h3>
<h2 id="unit">Unit</h2>
<h3 id="year">Year</h3>
<h3 id="month">Month</h3>
<h3 id="day">Day</h3>
<h3 id="hour">Hour</h3>
<h3 id="minute">Minute</h3>
<h3 id="second">Second</h3>
<h3 id="millisecond">Millisecond</h3>
<h3 id="nanosecond">Nanosecond</h3>
<h3 id="time">Time</h3>

This is a special case unit that only allows 2 uses: `=BTime` and `=ETime` giving 0:0:0.0 and 23:59:59.999 respectively.

