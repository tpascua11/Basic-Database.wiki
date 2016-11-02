Find the Second Least Amount of total harvested


Relation Algebra


AllButLow ← π(h1*)(h1.amounts > h2.amounts (Harvested(h1) x Harvested(h2))


2ndLow← Harvested - π(h1 *)(h1.amounts > h2.amounts (AllButLow(h1) x AllButLow(h2))


π(h1)(Harvest(h1)  |x| (2ndLow) )


Tuples Calculus
{h |  Harvest(h1) ^ E(h2) (Harvested(h2) ^ h2.amounts < h1.amounts
				^ ~ E(h3) ( Harvested(h3) ^ h3.amounts <  h.amounts




Domain Calculus
{h, b, s, f, amts, rDate, dDate | (harvested)(h, b, s, f, amts, rDate, dDate) ^
	^ E(amts2)( (harvested)(_,_,_,_, amts2, _,_) ^ atms2 != amts ^ amts2 < amts ^
     ~E(amts3) (harvested)(_,_,_,_,amts3,_,_) ^ atms2 != atms3 ^ atms < atms3
		)
	)
)














2. Find Fields that had no serious events this year


Relational Algebra
	π(fID)(Field - π(fID)
-- O(e.rDate >= 1/1/2015 ^ e.rDate <= 12/31/2015 ^ e.type != any disater)(Field Events)


Tuples Calculus
	{f | Field(f) ^ ~E(e)(FieldEvents(e) ^ e.rDate >= 1/1/2015 ^ e.rDate <= 12/31/2015 ^
					e.type != any disater ^ f.FID = e.FID
			         )


Domain Calculus
	fID | Field(fID, _) ^ ~((FieldEvents(_,fID, Disater, _, _)


3. Find An Employee who worked under all supervisor this year.
Relational Algebra
WorkersToSupervisor ← π(w1*, spervisor)(WorkersToGroup |X| HarvestGroup)
			    π(SSN)(WorkersToSupervisor / π(supervsior)(HarvestGroup)


Tuples Calculus




Domain Calculus
{E | Employee(e, _,_,_,_,_,_) ^ V(h) V(s)(HarvestGroup(h, s, _, _) →
					WorkersToGroup(e, h, _, _)
