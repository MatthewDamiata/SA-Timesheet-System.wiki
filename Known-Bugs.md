- If you clock in and then select a date range without the current day, you will be able to clock in a second time. This is because in the timetables controller, when it checks if you are currently clocked in, it doesn't check for ALL of the users timesheets.

- The unarchive user functionality does not work in certain scenarios (needs more testing before deployment -- not sure of the specific cases)

- When printing the timesheet, the table will [show extra boxes](https://imgur.com/JW78uER) on the right side due to it printing the outline for the hidden delete and edit button.

- When selecting a date range, if the user has clocked in on a certain day near the end of the day, even if the day falls in that range, it won't find that day. I suspect this has something to do with the datetime time-zone when selecting from the DB.

- Sometimes when you select a different user to be a manager for an organization and hit save, the ordering is messed up. Once refreshed, the ordering and managers are correct though.


