##Tables


     Employee(SSN, fName, mName, lName, BirthDate, Sex, Status).

     WorkersToGroup(SSN, hID, Date Started, Date Ended).

     HarvestGroup(hID , Supervisor, Date Started, Date Ended).

     Field(fID, Name)

     FieldEvents(eID, fID, type, Date Recorded, Description).

     Grape(gID, type, Description).

     PlantedWith(fID, gID, Date Recorded, Estimation Date).

     Box(bId, type).

     Storage(sID).

     Harvested(hID, bID, sID, fID, Total Box Harvested(or just amounts) , Date Recorded, Date Delivered).

## Queries To Do

1. Find the Second Least Amount of total harvested
2. List of fields that had no serious event.
3. Find An Employee who worked under all supervisor this year
4. List Employees who left before the harvest group disbanded for the year
5. For each field, list the lowest amount of harvest it got.
6. In this current Year, which month had the most harvested boxes
7. Check how much yellow grape is harvested
8. List Fields that were not harvested this year
9. Find Employees who never worked in a group with John Cena
10. Find storage that contained all types of grape

