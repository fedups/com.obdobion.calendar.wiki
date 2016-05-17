The CalendarFactory applies a list of modification instructions to a base date and returns a Calendar instance.  Each modification is processed in the order it is given.  Each modification instruction follows a strict format.  There is no reasonable limit to the number of modification instructions that can be applied in a single call to the CalendarFactory.

##### Format

`<direction><quantity><unit>`

`<direction>` can be `+`, `-`, or `=`.  And the lesser used directions of `>`, `>=`, `<` and `<=`.

`<qty>` will be any integer value or the single character of `E` or `B`.

`<unit>` can be one of these `year`, `month`, `weekofyear`, `weekofmonth`, `day`, `dayofweek`, `hour`, `minute`, `second` or `millisecond`.

No spaces are allowed with a format.  And at least one space must be inserted between formats if more than one is used

(ex: `+1day =eday`).


##### Directions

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

###### `weekofyear`

(B and E work on the current week)

###### `weekofmonth`

(B and E work on the current week) 

###### `day`

###### `dayofweek`

(B and E work on the current week, = is current week, - is previous week, and + is next week. Sunday is the first day of the week.) 

###### `hour`

###### `minute`

###### `second`

###### `millisecond` (a.k.a.: `ms`)

###### `time`

This is a special case unit that only allows 2 uses: `=BTime` and `=ETime` giving 0:0:0.0 and 23:59:59.999 respectively.

