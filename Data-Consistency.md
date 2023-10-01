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

***

```sql
-- BUILD historical view of flights records based of last record in history #MostRecentFlightInHistory
WITH MostRecentHistoryFlight AS
(
    SELECT 
		FlightId, 
		[Date], 
		[Departure], 
		[Landing], 
		[LandingCount], 
		[PlaneId],
		[PilotId],
		[PilotBackseatId],
		[StartTypeId],
		[StartedFromId],
		[LandedOnId],
		[TachoDeparture],
		[TachoLanding],
		[Description],
		[BetalerId],
		[LastUpdated],
		[LastUpdatedBy],
    ROW_NUMBER() OVER (PARTITION BY FlightId ORDER BY Created DESC) AS 'RowNumber'
    FROM FlightVersionHistory
) 
SELECT * INTO #MostRecentFlightInHistory FROM MostRecentHistoryFlight WHERE RowNumber = 1 order by 2 DESC

-- IDENTIFY Historic flights not having a record in flights 
SELECT * FROM #MostRecentFlightInHistory hist LEFT OUTER JOIN Flights f ON hist.FlightId = f.FlightId WHERE f.FlightId IS NULL ORDER BY hist.[Date]

-- IDENTIFY Flights with no Historic flight
SELECT * FROM Flights f LEFT OUTER JOIN #MostRecentFlightInHistory hist ON f.FlightId = hist.FlightId WHERE hist.FlightId IS NULL ORDER BY f.[Date] DESC 
```