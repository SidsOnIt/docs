```sh
cargo add chrono
```

```rust
use chrono::Utc

let current_time: DateTime<Utc> = Utc::now();

let month = current_time.format("strftime dsl code goes here")

```


# Prebuilds

.format(%H:%M:%S) -> 23:55:22
.format(%I:%M:%S) -> 11:55:22
.format(%I:%M:%S %p) -> 11:55:22 PM
.format(%m/%d/%Y) -> 07/14/2001
.format(%b %d %Y) -> Oct 02 1993
.format(%B %d %Y) -> October 02 1993
.format(%B %d %Y @ %I:%M:%S %p) -> October 02 1993 @ 11:55:22 PM

---
# strftime Dsl Key:

### Dates
%x = 07/08/01
%F = 2001-07-08
%v = 8-Jul-2001
### Years
%Y = year

### Quarters
%q = quarter number

### Months
%m = month number
%b = abbreviated month name
%B = full month name

### Weeks
%U = week number starting at first sunday 0..53
%W = week number starting at first monday 0..53
### Days
%d = day number, zero padded
%e = day number, space padded
%a = day name abbreviated
%A = full day name
%w sunday-saturday as 0..6
%u monday-sunday as 1..7
%j day of the year 001-366

### Hours
%H = military 0-23
%I (i) = normal time zero padded 01-12
%l (L) = normal time space padded 01-12

### Minutes
%M = minute 00-59

### Seconds
%S = seconds 00-60

### am/pm
%P am/pm
%p AM/PM
