# Domain related
Interval - Time between execution date and next deadline
Timeframe - Period between start date and deadline
Deadline - Last allowed day to execute task
Startdate - First allowed day to execute task
Execution date - Actual day that task is executed. Can be before(done) or after deadline(too late).

We will store the interval and timeframe in the task model.
We will store the execution date in the task record.
New deadline is calculated from execution date of current record.

Task model (recurring) vs executed task (record) vs planned task (planned)
executed task and planned task can be combined if needed


# Code related


***

# Documentation related

Global Task:<br>
This is a task that isn't department specific but lab wide (Cleaning general use machinery for example).