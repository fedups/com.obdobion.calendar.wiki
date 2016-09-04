"Calendar" is a utility to deal with Java date and time objects.  It is not a new type of date or time, instead it provides a focused interface to control the aspects of Java's standard date and time objects that are necessary in modern applications.

Java initially provided a Date class.  It was augmented by different libraries to be what was needed for applications.  Then Java introduced the Calendar class, which was still altered by third party libraries for basically the same reason.  Finally, or most likely, lately, Java has a new set of classes to support the new class called LocalDateTime.

Whatever the Java API is, "Calendar" provides a constant API for dealing with it.

Calendar allows an easy migration path from Calendar to LocalDateTime.  It also provides a simple language for applying modifications to a date/time to come up with a new date/time as a result.  Like changing a date to be the end of the same month, for instance. 