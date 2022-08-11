Welcome to SA Showcase

This project is made for demo purpose only.

# Understanding User Requirements/Intent
First part before developing anything is always to understand user intent/requirement and make necessary mapping for it.

```
1. User should not be able to create or edit a shift such that it is clashing with an existing shift. A shift is clashing if it overlaps with other shifts. Starting and ending at the same time is not considered overlapping.


2. User should be able to “publish” an entire week’s worth of shifts at a time. For example:
- Shift 1 starts on 30 October (Fri) 
- Shift 2 starts on 31 October (Sat) 
- Shift 3 starts on 02 November (Mon) 
- Shift 1 & 2 belong to the same week. 
- Shift 3 belongs to the following week. 
- A week is 7 days, starts on Monday and ends on Sunday.


3. User should not be able to edit or delete a shift after it’s been “published” 

4. User should not be able to create shifts in a “week” that is “published”
```
Based on requirement above, the main point that should be taken is :
* Shift can't be overlap! For 4 hours shift, for example 08:00-14:00 as 1st shift can only be followed with 14:00-18:00 or 15:00-19:00 but not 13:00-17:00 
* Shift is separated weekly, starting from monday and end to sunday
* Shift on published week can't be edited or added or deleted

There are also some constraint as this project already has starter boilerplate

# Struggle and Process
### Learning Curve Struggle
To be honest, I am pretty much unfamiliar with the stack (package,framework, etc) used in starter boilerplate. So I spent at least one day just to read and learn about them first. 
* Postgresql. Mainly I deal with MySQL/MariaDB RDBMS and ocassionally use MongoDB so using PostgreSQL is relatively new to me (only have use it back in college day in a *very brief* moment). However since the basic is using SQL language, the learning curve is not that steep. 
* HapiJS. This is tough one. I mainly use Laravel(PHP) as my preferred stack, especially after they release octane which technically allow laravel to be non-blocking just like Node server. Other than that I occassionally use Node + Express + Typescript as my backend stack. This is actually the first time I heard about HapiJS so I spent longer time to read documentation and example first. I still can't grasp HapiJS fully but I got the idea on how to add new controller, create new route, etc.. at least to make it running.
* TypeORM. This one also tough since I prefer Knex (since they have similar approach and structure like Laravel Query Builder). But after reading more documentation and example, I got the grasp of it and can perform some simple query (can't say about complex one with subquery, join,CTE,etc). A nice alternative for Knex though. 
* React. This is the toughest one! I commonly use Angular as my framework so it is a little bit hard to understand the flow and the lifecycle first. Luckily, React has big community so there are lots of examples to learn from. And boilerplate provided is also very concise and easy to read.
* ~~Redux~~ Don't have enough time to learn and implement this, though I would think that this is more like creating service in Angular (which can be used to share data across component?? please CMIIW)

### Boilerplate Version
Some of the package on boilerplate is not up-to-date and some of them already have breaking changes version (which would include documentation and example also). I am tempted to update the package, however, I decided not to update it for now. I am afraid that by updating them to latest version then there would be more regression to test and fix first. 

### Brainstorming solution
Since the boilerplate only provide CRUD for Shift entry, we would still need solution for "week publishing" process. I decided to make another table called 'week' which mainly hold information about weekdate that had been published, or in other word, we can check week that already published by querying this table.

Within the database, I would create validation trigger before insert,update, and delete so we can fulfill some of constraint requirements (e.g: shift time entry should make sense like start time should be less than end time, published week should start on monday and end on sunday and only 7 days long, etc). Backend then would only need to care about inserting, updating, deleting, and selecting.

For frontend solution, initially I want to use daterange picker from various available component. However as time spent and I got grasp of it, I think it will be better if we create custom component that can mimick requirements as close as possible.

### Requirements

# How it works
## validation logic
For time shift entry validation, basically there will be 3 logic 
1. Check if start time is < end time 
```sh
 IF NEW."endTime" <= NEW."startTime" THEN 
  	RAISE EXCEPTION 'end time cant be smaller or equal to start time ';
  END IF;
```
Pretty much obvious logic since shift with start time later than end time wouldn't make sense :)

2. Check if shift date is within published week
```sh
(SELECT COUNT(*) FROM week WHERE NEW.date BETWEEN week."dateStart" AND week."dateEnd")
```
If count > 0 then we will raise exception that can't add or update shift on published week

3. Check if shift time would be overlap each other *within same day*
```sh
SELECT COUNT(*) FROM shift 
WHERE (shift.date = NEW.date AND shift.id <> NEW.id 
AND ((NEW."startTime" >= shift."startTime" AND NEW."startTime" < shift."endTime") OR (NEW."endTime" > shift."startTime" AND NEW."endTime" < shift."endTime"))
    )
```
Okay, the logic behind checking overlap is like this : 
Within same day and not same ID (which means not edited), check if
* entered start time is not between existing start time and end time 
* entered end time is not between existing start time and end time
This logic work well for now, but please let me know if there's any flaw behind this logic.

As for week publshing logic, we will use 2 logic
1. Check if date entered would be one week 
```sh
IF  extract(day from (NEW."dateEnd" - new."dateStart") * interval '1 day') <> 6 THEN
        RAISE EXCEPTION 'Publish time should be one week (7 days)';
END IF;
```
and
2. Check if begin date is monday and end date is sunday
```sh
IF extract(dow from NEW."dateStart") <> 1 AND extract(dow from NEW."dateEnd") <> 0 THEN
        RAISE EXCEPTION 'shift time should start on monday and end on sunday ';
  END IF;
```

# Feature Implemented and Changelog
## 2022-07-31
Just consider this as a late submission since I just have time today to fiddle a little with this project
### Feature
* Add copy individual shift feature. This will help user to copy single shift (e.g: copy Morning shift and just change date to next day to enter next day shift)
* Add copy weekly shift feature. This will help user to copy entire week shift into next week. Please note that this feature will ignore invalid time shift (overlapped time, published week, etc)
* Add clear weekly shift feature. This will help user to clear weekly shift easily instead of deleting them one by one

### Fix
* Fix date on weekpicker component should be same as previous value when user navigating back from ShitForm page (either clicking back or add/update) 

## 2022-07-29
This is initial submission, all feature listed below supposed to be working
### Feature
* Add new shift to database. User can't add shift that would overlap with other shift on sameday and can't add shift on published week already
* Edit shift. User can't edit shift that would overlap with other shift on same day and can't edit shift that already on published week
* Delete shift. User can delete shift but can't delete shift that already on published week
* Publish week. User can publish a one week worth of shift which will be displayed on screen as week published with green label

### Bug Found
* ~~Weekpicker on Shift page would reset to current week after clicking back or save/update on ShiftForm page~~ 

## Proof Of Work
![Button disabled on published weeks](https://user-images.githubusercontent.com/17917649/184051130-9dc7d54a-5693-4500-abdc-d1546fcdca47.png)
`On a published weeks, some button will be disabled like publish button, add button, edit button, and delete button`
![Button enabled on non-published weeks](https://user-images.githubusercontent.com/17917649/184051407-630cb8f3-c2cd-4c7a-a811-5e2b52fb5e6b.png)
`On a non published weeks, all button will still be enabled`
![Can not edit/add on conflicting schedule with error message](https://user-images.githubusercontent.com/17917649/184051017-17cd9033-f110-4bf6-b4d3-ea451aa8c88a.png)
`Upon editing or adding new shifts, backend will throw error message if schedule have conflict`


# What Should (Would?) I Implement Next
* Implementing Redux as state container instead
* Creating login module and implement JWT as auth mechanism and security layer for calling API
* Do Unit Testing
* Update dependency for both backend and frontend to latest version available
* Build both backend and frontend and deploy to cloud container (Heroku?)

Since I don't have luxury of time to work on this project, above list might be done one by one (not in particular order) in future commit update
