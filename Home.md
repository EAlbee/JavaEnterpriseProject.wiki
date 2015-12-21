#Welcome to the JavaEnterpriseProject wiki!
## week 4 09/28
    10/3 - starting project...
## week 5 10/05
    psyching-myself-up
## week 6 10/12
    psyching-myself-up
## week 7 10/19
    psyching-myself-up
## week 8 10/26
>    20151031 - Using last semester project to start creating some Java Classes.  Not sure if this is the best way to start. Starting with the search aspects of the project.  Have Authentication working using Sample database. Copied src packaging from previous project; probably don't need all that depth.  Should move previous project docs to this repository. 

>    20151101 - Augmented my table layout on paper.

## week 9 11/2
>    20151107 - Created Hibernate Dao and connected to temp table with a few records.  Needed to figure out which types(dates..etc.) the Hibernate cfg file would take compared to database types.  And compared to parameters in a test driver class.

## week 10 11/9
>    20151112 - Trying to get basic info to return

>    20151113 - Troubleshooting why I'm not getting any data back.  Reworked the dao.  In debug I can see Hibernate is giving me values back with hql.  Finally found the jsp was getting an error because it didn't have JSTL jar.  I should make this a custom tag later.  Added the jar and noticed 'getID' should be 'getId' (lower d)!  I am now getting results on jsp. whew.

## week 11 11/16
>    20151117 - Added log4j and watched the videos on log4j and junit which were good for remembering...Had issues testing on my home mac.  Also had issues with Hibernate jar files and mySql jars missing from locations in intelliJ.

>    20151118 - synced up my home mac and school windows VM to have same jar locations and mySql table setups/data.  Tried using Hibernate hql but gave up.  Leaving code commented out in dao 'searchRestaurantName'.  Using the Criteria option with Hibernate instead.  Having trouble with the what junit tests to develop.  took 1/2 day off from work, 7 hours in the lab!

>    20151122 - Filling out the dao for different different db commands.

## week 12 11/23
>    20151124 - Added an 'add' servlet and created jsp to display/search/add.  Had some trouble adding a double amount.  The solution for db = decimal(4,2); hibernate and bean are double; jsp = text.  
Created a junit test to find record in db with 'foodItem' = 'steak'.  
Walked through project with Paula.
Was having trouble with the double truncating trailing 0 on the currency. spent a couple hours trying to resolve with <fmt>; no luck.

## week 13 11/30
>    20151202 - Adding bootstrap to project.  

>    20151204 - Trying to get bootstrap and jquery to add calendar datepicker. Very troublesome

>    20151205 - got the datepicker to add a date to the database.  Then display wasn't working.  Very difficult.  The date had to be changed to calendar object.  The setter for date needed code added to convert jsp's string date.  the return was difficult also.  Used calendar as return and got a very long gregorian data dump.  expression language value to clean up was <td>${restaurant.getVisitDate().time}</td>

## week 14 12/07
>    20151210 - Add formatting to datepicker

>    20151211 - research Yelp Api

>    20151212 - add Yelp and got JSON return

>    20151213 - continue with Yelp.  Separated functions into separate JSPs for a cleaner look.

>    20151214 - add Yelp libraries to project, I think.

>    20151221 - add Total of costs.  Right justify amounts and format with 2 decimal places. "0.00"