Checking for general data consistency on the system registrations. 
It is important for the statistics that the recorded flights are bound to the right entities. 

## Evaluate duplication of Planes, Locations, Pilots 

```sql
SELECT * FROM Planes WHERE Registration IN (
  SELECT Registration FROM Planes GROUP BY Registration HAVING COUNT(*) > 1)

SELECT * FROM Locations WHERE Name IN (
  SELECT Name FROM Locations GROUP BY Name HAVING COUNT(*) > 1)

SELECT * FROM Pilots WHERE Name IN (
  SELECT Name FROM Pilots GROUP BY Name, ClubId HAVING COUNT(*) > 1)
```

***

## Check for invalid ids on Planes, Locations, Pilots 

```sql

-- Validate planeids in Planes
SELECT * FROM Flights f LEFT OUTER JOIN Planes p ON f.PlaneId = p.PlaneId WHERE f.PlaneId != NULL AND p.PlaneId IS NULL

-- Validate locationIds in Locations
SELECT * FROM Flights f LEFT OUTER JOIN Locations l ON f.StartedFromId = l.LocationId WHERE f.StartedFromId != NULL AND l.LocationId IS NULL
SELECT * FROM Flights f LEFT OUTER JOIN Locations l ON f.LandedOnId = l.LocationId WHERE f.LandedOnId != NULL AND l.LocationId IS NULL
SELECT * FROM Clubs c LEFT OUTER JOIN Locations l ON c.LocationId = l.LocationId WHERE c.LocationId != NULL AND l.LocationId IS NULL

-- Validate pilots ids are present in Pilots 
SELECT * FROM Flights f LEFT OUTER JOIN Pilots p ON f.PilotId = p.PilotId WHERE f.PilotId != NULL AND p.PilotId IS NULL
SELECT * FROM Flights f LEFT OUTER JOIN Pilots p ON f.PilotBackseatId = p.PilotId WHERE f.PilotBackseatId != NULL AND p.PilotId IS NULL
SELECT * FROM Flights f LEFT OUTER JOIN Pilots p ON f.BetalerId = p.PilotId WHERE f.BetalerId != NULL AND p.PilotId IS NULL
SELECT ae.* FROM AppliedExercises ae LEFT OUTER JOIN Pilots p ON ae.Instructor_PilotId = p.PilotId WHERE ae.Instructor_PilotId != NULL AND p.PilotId IS NULL
```

***

## Flights.HasTrainingData
Identify invalid HasTrainingData records in Flights where flight is present in AppliedExercises

```sql
-- Identify invalid HasTrainingData records in Flights where flight is present in AppliedExercises records
  SELECT DISTINCT f.*, ae.Instructor_PilotId, (SELECT TOP 1 [Name] FROM Pilots WHERE PilotId = ae.Instructor_PilotId), (SELECT TOP 1 [Email] FROM Pilots WHERE PilotId = ae.Instructor_PilotId)
  FROM Flights f inner join AppliedExercises ae 
	ON f.FlightId = ae.FlightId
  WHERE f.HasTrainingData = 0
  ORDER BY StartedFromId, ae.Instructor_PilotId, [LastUpdated] DESC

-- Evaluate invalid HasTrainingData records where no AppliedExercises are present
  SELECT DISTINCT f.*, ae.Instructor_PilotId, (SELECT TOP 1 [Name] FROM Pilots WHERE PilotId = ae.Instructor_PilotId), (SELECT TOP 1 [Email] FROM Pilots WHERE PilotId = ae.Instructor_PilotId)
  FROM Flights f LEFT OUTER join AppliedExercises ae 
	ON f.FlightId = ae.FlightId
  WHERE f.HasTrainingData = 1 and ae.FlightId IS NULL 
  ORDER BY StartedFromId, ae.Instructor_PilotId, [LastUpdated] DESC 
```

***

## Historical view of flights records vs actual flight records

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