## Employee (Strong Entity)
Purpose: To keep track of the history of workers and their personal information.
This entity is usually updated when the new employee enters or when the other new employee enters in. In relationship with other entries, it shares the employee’s name and SSN.

### Attributes
Name (Composite) - this holds 3 string values: first, middle, and last name.

Social Security Number (simple) - holds the employee number id.

BirthDate:(Simple, Derived)) - to determine age, Derived from date.

Gender:(simple) - can be set as two values: male, and female.

Status:(simple) - can be set as two values: retired, working.

`Candidate Keys:` 
Name, Social Security Number

`Primary Key:` 
Social Security Number

`Field to be Indexed:`
 Name, SSN

## Harvest Group (Strong Entity)
Purpose: Employees that are working must be part of the Harvest Crew. By using Harvest Crew we can generalize the employees as a single group who are working at a specific time and place. This is not usually updated.. This is usually updated annually or if there's a needed change.

### Attributes
Group ID(simple) - This gives the identity of harvest group. Value might be Hexadecimal, or just decimal.

Date Started(Simple, Derived) - This is the date when the harvest group is made.

Supervisor (simple) - a  Supervisors can watch a group.

`Candidate Keys: ` Group ID, Supervisor

`Primary Keys:`  Group ID

`Field to be Indexed: `ID, Supervisor







