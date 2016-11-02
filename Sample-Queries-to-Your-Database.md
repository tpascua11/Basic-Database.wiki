 ## Tables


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
