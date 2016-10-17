Although not everything in the design of a database can be understood through the layout of an Entity-Relationship model, it does have its advantages.  An ER model is ideal for the non-technical user and those with inexperience in the field.  The model allows a wide range of users to understand the basic structure of the database design that aids in the better understanding of the relationships and attributes to which the data is applied to through the entities within the model.  

## Converting Entity Types to Relations

The Entity-Relationship model is a way to display the database design that provides a visual representation of the data and where it is being stored.  A conceptual model design is the higher-level design where we can see the entity names and relationships in a database model. A graphical design, however, is not enough to complete the task of building a database design.  It is then that the Relational Database model is created from the Entity-Relationship model to further assist in the understanding of the database application.  A task such as this means that a transition must be made between the two database models where the RDBM is designed to compute the necessary logic that follows the ER model.  The RDBM takes a further step in including the attributes and the primary and foreign keys that the database application will hold.  There are methods for conversion that will be discussed to in more detail.

## Conversion From Frelationship Types to Relations

### Relationship types with one-to-one, one-to-many, many-to-one ,and many-to-many relationships.

In 1:1

     Add Primary Keys between each 1:1 entities as foreign keys.
     Merge those relationships together as 1 relationship
     Use a third relation that combines both primary keys of each 1:1 entities

In 1:N or N:1

     From the many(N-side) side of entity add the 1-side primary key
     Make a third relation that combines both primary keys of each entities

In M:N
     Make a third relation that combines both primary keys of each entities


'IsA' (superclass and subclass) relationship
 Similar to 1:1 and 1:N relationship re can separate make a superclass a relation and the subclasses as a relations. Then We make subclasses hold the superclass primary key.


'HasA' relationship
A relation can have a primary key as a foreign key of another relation.


Relationship type involving other relationship type
Both relationship types must have surrogate key so  can have each others surrogate key and be able to target each other.
or respond through other relation type that close to relation or relation(s0 that are close to the separate relationshiptype .


Recursive relationship (involving one entity type)
Add a new foreign key that targets the primary key of the same relations

relationships involving more than 2 entity types
a relation involving more than 2 entity types can hold their primary keys as foreign keys. or make a relation that hold a surrogate key that place it to the other entities.

Relationship and Categories (or unions) types
Make a relation that has the attributes and a surrogate key as the primary key of this relation. Then inserted in a superclass as a foreign key.


