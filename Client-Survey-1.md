# Confirmation of requirements
Users: Analysts, Department Managers, Managers

1. Analyst will use this system by phone. Managers will use this system by computer. The system should be responsive.
2. Users should see the tasks that are relevant for them. Analists see tasks that are assigned to their role. Department
managers see all the tasks of their departments. Managers see all the tasks of the entire company.
3. Analysts use this system for three purposes: See their tasks, Check off tasks, and discuss tasks with collegaues .
4. Managers want to add and edit tasks. Tasks can not be removed, but can be set inactive.
5. Tasks are assigned to a role and a department. Multiple analysts can have the same role. A task should be completed by an analyst 
with the correct role.
6. Managers want to view a history of all the tasks that have been completed. This history should never be deleted.
The history system can also be used to view upcoming tasks. The history system should have an export button.
7. Managers need to be able to manage roles and departments. Maybe this can be automated?
8. Task lists should be searchable and filterable. Filters that are atleast required are: department, role, status.
You can also search by name.
9. Integration and automation is the main purpose of this system. This system should be integrated with a mailing system.
And should also be integrated with an excel backup system. It could also be linked to a calender system.


Response: Planned tasks should be visible to all users.
Checkoff of a task should include a form to note down any observations when checking off a task.

# Confirmation of project structure
The developers of this project are Thomas Vrielink, Tuyan Tatliparmak, Peter Diepstraten, Students of ItVitae.
This project is an assignment for the study "Java Software Developer" from ItVitae.
The students have four weeks for this project. It started on 19 february and ends on 22 march.
The students would like to share this project with future employers.
Therefore, the code of this project is made publicly accessible on github.

Does the product owner agree with these terms?
Response: The product owner does agree with these terms. It is fine that we share this version with future employers and others. The product owner does request that a separate version is made for this company at the end, so that they can separate their data from this project data. This is a matter of deployment. We agree with this.

# Confirmation of project definitions
In this project, there are two key terms: interval and timeframe.
We want to confirm our understanding of these terms.

To define these terms, we also like the define the following terms:
Startdate, Execution date, Enddate.

Startdate is the first day that an analyst is allowed to checkoff a task.
Enddate is the last day that an analyst is allowed to checkoff a task (to be on time), otherwise they are too late.
Executiondate is the day that an analyst checks off the task, this can be before the enddate or after the enddate. If it is before the enddate, it is on time. If it after the enddate, it is too late.
A task can not be checked off before the start date.

Now, we define interval and timeframe using the following definitons:
- interval = time between execution date & next enddate.
- timeframe = time between startdate and enddate.

This leads to the following formulas:
- enddate = execution + interval
- startdate = enddate - timeframe

Response: These definitions are correct.

# Planning of review sessions
We have review sessions on: 1 march, 15 march, 22 march.
Do the product owners agree to meet on these days online at 11:00 AM.

Response: They agree, we will meet on fridays on 11:00 AM.

# Questions

## Do the product owners want a task comment system for analysts? 
Response: Yes, they would like that. See the response on the first question (confirmation of requirements).
Notes should be visible for other employees aswell.

## Any other questions or comments?
We are welcome to pitch our product at the company, an d get a tour.
We can plan such a meeting on one of our review sessions.





