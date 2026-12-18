```python
rip = _input.all()[0]['json']['currentDate']

year = rip[0:4]
month = rip[5:7]
day = rip[8:10]
hour = rip[11:13]
minute = rip[14:16]
second = rip[17:19]

def standardhour(hour):
  hour = int(hour)
  
  if hour == 0:
    return "12" 
  elif hour > 12:
    return str(hour - 12)
  else:
    return str(hour)

def ampm(hour):
  hour = int(hour)
  
  if hour == 0:
    return "PM" 
  elif hour > 12:
    return "PM"
  else:
    return "AM"

def monthname(month):
  month = int(month)

  match month:
    case 1:
      return 'January'
    case 2:
      return 'February'
    case 3:
      return 'March'
    case 4:
      return 'April'
    case 5:
      return 'May'
    case 6:
      return 'June'
    case 7: 
      return 'July'
    case 8: 
      return 'August'
    case 9:
      return 'September'
    case 10:
      return 'October'
    case 11:
      return 'November'
    case 12: 
      return 'December'
    case _:
      return 'ERROR in monthname function'
  

return [

    {'hour': f'{standardhour(hour)}'},
    {'hour military': f'{hour}'},
    {'minute': f'{minute}'},
    {'time military': f'{hour}:{minute}'},
    {'time standard': f'{standardhour(hour)}:{minute}'},
    {'time standard ampm': f'{standardhour(hour)}:{minute} {ampm(hour)}'},
    {'date standard': f'{monthname(month)} {day}, {year}'},
    {'full standard': f'{standardhour(hour)}:{minute} {ampm(hour)} {monthname(month)} {day}, {year}'},
    {'full standard reversed': f' {monthname(month)} {day}, {year} {standardhour(hour)}:{minute} {ampm(hour)}'},
    {'full military': f'{hour}:{minute} {monthname(month)} {day}, {year}'},
    {'full military reversed': f'{monthname(month)} {day}, {year} {hour}:{minute}'}
    
]
```