## Employee (Strong Entity)
Purpose: To keep track of the history of workers and their personal information.
This entity is usually updated when the new employee enters or when the other new employee enters in. In relationship with other entries, it shares the employee’s name and SSN.

### Attributes
Name (Composite) - this holds 3 string values: first, middle, and last name.

Social Security Number (simple) - holds the employee number id.

BirthDate:(Simple, Derived)) - to determine age, Derived from date.

Gender:(simple) - can be set as two values: male, and female.

Status:(simple) - can be set as two values: retired, working.

### Keys And Index

_**Candidate Keys:**_ Name, Social Security Number

_**Primary Key:**_ Social Security Number

_**Field to be Indexed:**_ Name, SSN

## Harvest Group (Strong Entity)
Purpose: Employees that are working must be part of the Harvest Crew. By using Harvest Crew we can generalize the employees as a single group who are working at a specific time and place. This is not usually updated.. This is usually updated annually or if there's a needed change.

### Attributes
Group ID(simple) - This gives the identity of harvest group. Value might be Hexadecimal, or just decimal.

Date Started(Simple, Derived) - This is the date when the harvest group is made.

Supervisor (simple) - a  Supervisors can watch a group.

### Keys And Index

_**Candidate Keys:**_ Group ID, Supervisor

_**Primary Keys:**_  Group ID

_**Field to be Indexed:**_ ID, Supervisor

## Fields(Strong Entity)
Purpose: To keep track of all the fields that are going to be harvested. Fields contains a type and field. It is usually updated when the field is first planted, when it can be harvested, and when it
is fully harvested.
### Attributes
Name(simple) - is the name of the field

Field ID(simple) - is a unique identifier

### Keys And Index

_**Candidates Keys:**_ Field ID

_**Primary Keys:**_ Field ID

_**Field to be Indexed:**_ Field ID, Name

## Field Events(Strong Entity)
Purpose: To Keep track of the vents that happen to a certain field. It contains a type and a description. This is updated when something major  happens to a field.
### Attributes
Field Events ID - is the unique identifier for this entity.

Type(simple) - is the name of type of events such as natural disturbance or pesticide problems.

Description(simple) - is the description of what happen to the field

### Keys And Index
_**Candidates Keys:**_ Field Events ID

_**Primary Keys:**_ Type

_**Field to be Indexed:**_ Type, Field Events ID


## Grape Type
Purpose: To Keep a list of grape types available. (It will probably hold more information to provide more information about a certain grape). It will currently have description.

### Attributes
Grape ID - is the unique  identifier for this entity

Grape Type (simple) - is the name of a unique grape type

Description(simple) - is the description of the unique grape.

### Keys and Index
_**Candidates Keys:**_ Grape Type 
**_Primary Keys:_** 
_**Field to be Indexed:**_ Grape Type

## Location (Weak Entity)
Purpose: To show companies usable lands.
This is usually updated once the company owns a new land.
This keeps track of where the company can grow things or place new infrastructure

Address(simple) has the address

City(simple) city name

State(simple) state name

Size(simple) size of the land

### Keys and Index
_**Candidates Keys: **_Address, City, State, Size

_**Primary Keys:**_

_**Fields to be Indexed: **_Address, State, City

## Boxes(Weak Entity)
Purpose: This serves as the case holding for the Pickings.
### Attributes:
BoxType(simple) boxes may be a different type which holds a different amount of weight

Boxes ID(Simple) Identity of the collected boxes

### Keys and Index
_**Candidates Keys:**_ 

_**Primary Key:**_ Boxes ID

**__Fields to be Indexed:__** Boxes ID, BoxType

## Storage(Strong Entity)
Purpose: This serves as storages for the boxes received
This keeps hold of all the boxes

### Attributes:
Room(simple) is where the  grapes are kept

Type(simple) may vary is size and design.

### Keys and Index

_**Candidates: **_ Room, Type

_**Primary Key:**_ Type ID

_**Field to be Indexed**_: by Room, Type










