┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of the month (1 - 31)
│ │ │ ┌───────────── month (1 - 12 or JAN - DEC)
│ │ │ │ ┌───────────── day of the week (0 - 6 or SUN - SAT; 7 is also SUN in many implementations)
│ │ │ │ │
* * * * * command_to_run

Cron takes (5) Arguments each separated with a space.

Everyday at midnight:
    0 0 * * *

Every Minute:
    * * * * *

Every Hour:
    0 * * * *

Every Month at midnight on the 1st:
    0 0 1 * *

Every Weekday at noon:
    0 12 * * MON-FRI
