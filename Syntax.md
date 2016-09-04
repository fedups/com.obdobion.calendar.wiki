The CalendarFactory applies a list of modification instructions to a base date and returns an instance of a LocalDateTime.  Each modification is processed in the order it is given.  Each modification instruction follows a strict format.  There is no reasonable limit to the number of modification instructions that can be applied in a single call to the CalendarFactory.

##### Format

`<direction><quantity><unit>`

`<direction>` can be `+`, `-`, or `=`.  And also `>`, `>=`, `<` and `<=`.

`<qty>` will be any integer value or the single character of `E` or `B`.

`<unit>` can be one of these: `year`, `month`, `day`, `hour`, `minute`, `second` or `millisecond`.

No spaces are allowed within a format.  And at least one space must be inserted between formats if more than one is used

(ex: `+1day =eday`).


##### Direction

###### `+` - add

###### `-` - subtract

###### `=` - exact 

###### `>` - next

###### `>=` - next or this

###### `<` - previous

###### `<=` - previous or this

##### Quantity

###### `<integer>`

###### `B`

###### `E`

##### Unit

###### `year`

###### `month`

###### `day`

###### `hour`

###### `minute`

###### `second`

###### `millisecond` (a.k.a.: `ms`)

###### `nanosecond`

###### `time`

This is a special case unit that only allows 2 uses: `=BTime` and `=ETime` giving 0:0:0.0 and 23:59:59.999 respectively.

