Checking for general data consistency on the system registrations. 
It is important for the statistics that the recorded flights are bound to the right entities. 

```sql
SELECT * FROM Planes WHERE Registration IN (
  SELECT Registration FROM Planes GROUP BY Registration HAVING COUNT(*) > 1)

SELECT * FROM Locations WHERE Name IN (
  SELECT Name FROM Locations GROUP BY Name HAVING COUNT(*) > 1)

SELECT * FROM Pilots WHERE Name IN (
  SELECT Name FROM Pilots GROUP BY Name, ClubId HAVING COUNT(*) > 1)
```