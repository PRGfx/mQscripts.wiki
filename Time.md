This library offers some time-related functions.

**Requirements**  
These functions require the TextLib with exact this name.

**File**
Time.Script.txt

Functions
----
**Boolean Time_IsLeapYear(Integer _Year)**  
Returns whether the given year is a leap year.  
  
**Integer Time_Timestamp([Integer _UTCOffset])**  
Returns the Unix Timestamp in seconds from the [CurrentLocalDateText](http://tmrankings.com/maniascript/html/struct_c_ml_script.html#ac8578a930ce45661670d89899927adbd) field, thus you might want to consider giving an offset to the UTC time.  
  
**Integer Time_Timestamp(Integer _Year, Integer _Month, Integer _Day, Integer _Hour, Integer _Minute, Integer _Second[, Integer _UTCOffset])**  
Returns the Unix Timestamp in seconds for the given date.  
  
**Text Time_Date(Integer _Timestamp)**  
Returns the date as string in the format of CurrentLocalDateText (yyyy/mm/dd hh:ii:ss) for the given timestamp.