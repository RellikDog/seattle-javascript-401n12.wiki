There are 7 built in object subtypes.  
String - a sequence of characters - 'hello grader'

Number - according to MDN: a number object is a wrapper object allowing you to work with numerical values. - 502

Boolean - true or false also binary - true

Object - data object stored with key/ value pairs - {iNeed: aHero, imHoldingOut: untilTheEndOfTheNight}

Function - code snippet that can be called - var foo = bar => bar*2;

Array - data object with indexes stored at numbered points - ['a', 'b', 1, 2, 'murica', false, [{objInArray: true}, { objInArray: true}],];

Date - creates a date object using a unix time stamp that is the number of miliseconds since 1970 https://mzl.la/1fvwX1i - new Date(); gives current time by system settings.

RegExp - "The RegExp constructor creates a regular expression object for matching text with a pattern." - MDN article on RegExp objects - new RegExp(/\d/g);

Error - used to create a report when a runtime error occurs - return superagent.get(blahblahAPIaddressblahblah).then().catch( new Error );

  