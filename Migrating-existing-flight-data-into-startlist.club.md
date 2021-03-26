# From startlist.club project to startlist.club project

## Importing resources that are not present
Start from the Flights table and evaluate all required references you will need to map into for migrating flights. 

### Pilots 
Generating insert script and hand editing so you remove the id field and change the clubid to the target system club, also remove any potential existing pilots already on target database. 

### Planes
Example import of Planes from a locale instance of startlist.club in VSK 
The generated SQL was extended with `Registration not in ('OY-XHW','OY-EXJ','OY-XGG','OY-XTL','PH-1457','OY-XDP','OY-XSZ','OY-SEX')` for removing planes already present in the target system. 

```sql
DECLARE @fields VARCHAR(max); SET @fields = '[Registration],[CompetitionId],[Class],[Type],[Model],[Seats],[Engines],[StartTypeId],[CreatedTimestamp],[CreatedBy],[LastUpdatedTimestamp],[LastUpdatedBy]' -- your fields, keep []
DECLARE @table VARCHAR(max); SET @table = 'Planes' -- your table

DECLARE @Sql VARCHAR(max)
SET @Sql = 'DECLARE @s VARCHAR(MAX)
SELECT @s = ISNULL(@s + '' UNION '', ''INSERT INTO ' + @table + '(' + @fields + ')'') + CHAR(13) + CHAR(10) +
    ''SELECT '' + ' + REPLACE(REPLACE(REPLACE(@fields, ',', ' + '', '' + '), '[', ''''''''' + CAST('),']',' AS VARCHAR(max)) + ''''''''') +' FROM ' + @table + '
PRINT @s'
PRINT @Sql
EXEC (@Sql)
```

## Creating target mapping tables for flights related tables
Operating with the below approach lets you import the map data to the source database for later generating the flight insert scripts including the business key of the target system. 
On the way custom editing can take place if required for cleaning the mapping data (type differences in pilot names or locations)

```sql
-- =============================================
-- Description: Create sql for creating mapping tables for migrating data from different sources to startlist.club
-- provide your fields with , and keep [] and then table 
-- Changelog: 
-- 2021-03-26  Jan Hebnes  Created
-- =============================================
CREATE OR ALTER procedure [dbo].[system_GenerateScriptForMapTable]
	@table VARCHAR(max),
	@fields VARCHAR(max)
as
begin
DECLARE @Sql VARCHAR(max)
SET @Sql = 'DECLARE @s VARCHAR(MAX)
SELECT @s = ISNULL(@s + '' UNION '', ''SELECT ' + @fields + ' INTO ' + @table + 'Map FROM (SELECT NULL as '+ REPLACE(@fields, ',', ', NULL as ') +' UNION '') + CHAR(13) + CHAR(10) +
''SELECT '' + ' + REPLACE(REPLACE(REPLACE(@fields, ',', ' + '', '' + '), '[', ''''''''' + CAST('),']',' AS VARCHAR(max)) + ''''''''') +' FROM ' + @table + '
PRINT @s + '') target'''
PRINT @Sql
EXEC (@Sql)
end

EXEC [dbo].[system_GenerateScriptForMapTable] 'Clubs', '[ClubId],[Name],[LocationId]'
EXEC [dbo].[system_GenerateScriptForMapTable] 'Planes', '[PlaneId],[Registration]'
EXEC [dbo].[system_GenerateScriptForMapTable] 'Pilots', '[PilotId],[Name],[ClubId]' 
EXEC [dbo].[system_GenerateScriptForMapTable] 'Locations', '[LocationId],[Name]' 
EXEC [dbo].[system_GenerateScriptForMapTable] 'StartTypes', '[StartTypeId],[Name]' 
```

The pilot list is very big so the result in restricted in the result text view, but instead of changing the default result size you can change the outputted generating script with a where club id and use a SELECT instead of a print, that will give the full script only for the relevant pilots in the club that is being migrated

```sql
DECLARE @s VARCHAR(MAX)
SELECT @s = ISNULL(@s + ' UNION ', 'SELECT [PilotId],[Name],[ClubId] INTO PilotsMap FROM (SELECT NULL as [PilotId], NULL as [Name], NULL as [ClubId] UNION ') + CHAR(13) + CHAR(10) +
'SELECT ' + '''' + CAST(PilotId AS VARCHAR(max)) + '''' + ', ' + '''' + CAST(Name AS VARCHAR(max)) + '''' + ', ' + '''' + CAST(ClubId AS VARCHAR(max)) + '''' FROM Pilots WHERE ClubId = 13 
 SELECT @s + ') target' 
```
## Flight Ids Detection
Generate physical table on target with 
```sql
SELECT [FlightId], [Date] INTO FlightIdKeys FROM Flights 
```
Export FlightIdKeys data from target to source for allowing the detection of conflicting flightid keys
Drop after export.
Import on source with the following table including a column FlightIdReplacement for generating id when we have conflicting ids 

```sql
CREATE TABLE [dbo].[FlightIdKeys](
	[FlightId] [uniqueidentifier] NOT NULL,
	[Date] [datetime] NOT NULL,
	[FlightIdReplacement] [uniqueidentifier] NULL,
) ON [PRIMARY]
GO
```

## Fitting mapping tables into the Flight of the source 

### [Flights]
 
```sql
CREATE VIEW [dbo].[FlightsMapped] AS 
SELECT [Flights].[FlightId]
      ,[Flights].[Date]
      ,[Flights].[Departure]
      ,[Flights].[Landing]
      ,[Flights].[LandingCount]
	  ,[Flights].[PlaneId] as [PlaneId→]
      ,PlanesMap.[PlaneId] 
      ,[Flights].[PilotId] as [PilotId→]
	  ,PilotsMap.[PilotId] 
      ,[Flights].[PilotBackseatId] as [PilotBackseatId→]
	  ,[PilotsBackseatMap].PilotId as [PilotBackseatId]
      ,[Flights].[StartTypeId] as [StartTypeId→]
	  ,StartTypesMap.StartTypeId as [StartTypeId]
      ,[Flights].[StartedFromId] as [StartedFromId→]
	  ,[LocationsMap].LocationId as [StartedFromId]
      ,[Flights].[LandedOnId] as [LandedOnId→]
	  ,LocationsMapLanded.[LocationId] as [LandedOnId]
      ,[Flights].[TachoDeparture]
      ,[Flights].[TachoLanding]
      ,[Flights].[TaskDistance]
      ,[Flights].[Description]
      ,[Flights].[BetalerId] as [BetalerId→] 
	  ,[PilotsBetalerMap].PilotId as [BetalerId]
      ,[Flights].[StartCost]
      ,[Flights].[FlightCost]
      ,[Flights].[TachoCost]
      ,[Flights].[LastUpdated]
      ,[Flights].[LastUpdatedBy]
      ,[Flights].[RecordKey]
      ,[Flights].[Deleted]
  FROM [FlightJournal_VSK].[dbo].[Flights] 
	LEFT OUTER JOIN Planes ON Planes.PlaneId = Flights.PlaneId
	LEFT OUTER JOIN PlanesMap ON PlanesMap.Registration = Planes.Registration
	LEFT OUTER JOIN Pilots ON Pilots.PilotId = Flights.PilotId
	LEFT OUTER JOIN PilotsMap ON PilotsMap.[Name] = Pilots.[Name]
	LEFT OUTER JOIN Pilots as [PilotsBackseat] ON [PilotsBackseat].PilotId = Flights.[PilotBackseatId]
	LEFT OUTER JOIN PilotsMap as [PilotsBackseatMap] ON [PilotsBackseatMap].[Name] = [PilotsBackseat].[Name]
	LEFT OUTER JOIN StartTypes ON StartTypes.StartTypeId = Flights.StartTypeId
	LEFT OUTER JOIN StartTypesMap ON StartTypesMap.[Name] = StartTypes.[Name]
	LEFT OUTER JOIN Locations ON Locations.LocationId = Flights.[StartedFromId]
	LEFT OUTER JOIN LocationsMap ON LocationsMap.[Name] = Locations.[Name]
	LEFT OUTER JOIN Locations as LocationsLanded ON LocationsLanded.LocationId = Flights.[LandedOnId]
	LEFT OUTER JOIN LocationsMap as LocationsMapLanded ON LocationsMapLanded.[Name] = LocationsLanded.[Name]
	LEFT OUTER JOIN Pilots as [PilotsBetaler] ON [PilotsBetaler].PilotId = Flights.[BetalerId]
	LEFT OUTER JOIN PilotsMap as [PilotsBetalerMap] ON [PilotsBetalerMap].[Name] = [PilotsBetaler].[Name]
```

### [FlightVersionHistory] 

```sql
CREATE VIEW [dbo].[FlightVersionHistoryMapped] AS 
SELECT [FlightVersionHistory].[FlightId]
      ,[FlightVersionHistory].[Created]
	  ,[FlightVersionHistory].[State]
      ,[FlightVersionHistory].[Date]
      ,[FlightVersionHistory].[Departure]
      ,[FlightVersionHistory].[Landing]
      ,[FlightVersionHistory].[LandingCount]
	  ,[FlightVersionHistory].[PlaneId] as [PlaneId→]
      ,PlanesMap.[PlaneId] 
      ,[FlightVersionHistory].[PilotId] as [PilotId→]
	  ,PilotsMap.[PilotId] 
      ,[FlightVersionHistory].[PilotBackseatId] as [PilotBackseatId→]
	  ,[PilotsBackseatMap].PilotId as [PilotBackseatId]
      ,[FlightVersionHistory].[StartTypeId] as [StartTypeId→]
	  ,StartTypesMap.StartTypeId as [StartTypeId]
      ,[FlightVersionHistory].[StartedFromId] as [StartedFromId→]
	  ,[LocationsMap].LocationId as [StartedFromId]
      ,[FlightVersionHistory].[LandedOnId] as [LandedOnId→]
	  ,LocationsMapLanded.[LocationId] as [LandedOnId]
      ,[FlightVersionHistory].[TachoDeparture]
      ,[FlightVersionHistory].[TachoLanding]
      --,[FlightVersionHistory].[TaskDistance]
      ,[FlightVersionHistory].[Description]
      ,[FlightVersionHistory].[BetalerId] as [BetalerId→] 
	  ,[PilotsBetalerMap].PilotId as [BetalerId]
      --,[FlightVersionHistory].[StartCost]
      --,[FlightVersionHistory].[FlightCost]
      --,[FlightVersionHistory].[TachoCost]
      ,[FlightVersionHistory].[LastUpdated]
      ,[FlightVersionHistory].[LastUpdatedBy]
      --,[FlightVersionHistory].[RecordKey]
      ,[FlightVersionHistory].[Deleted]
  FROM [FlightJournal_VSK].[dbo].[FlightVersionHistory] 
	LEFT OUTER JOIN Planes ON Planes.PlaneId = [FlightVersionHistory].PlaneId
	LEFT OUTER JOIN PlanesMap ON PlanesMap.Registration = Planes.Registration
	LEFT OUTER JOIN Pilots ON Pilots.PilotId = [FlightVersionHistory].PilotId
	LEFT OUTER JOIN PilotsMap ON PilotsMap.[Name] = Pilots.[Name]
	LEFT OUTER JOIN Pilots as [PilotsBackseat] ON [PilotsBackseat].PilotId = [FlightVersionHistory].[PilotBackseatId]
	LEFT OUTER JOIN PilotsMap as [PilotsBackseatMap] ON [PilotsBackseatMap].[Name] = [PilotsBackseat].[Name]
	LEFT OUTER JOIN StartTypes ON StartTypes.StartTypeId = [FlightVersionHistory].StartTypeId
	LEFT OUTER JOIN StartTypesMap ON StartTypesMap.[Name] = StartTypes.[Name]
	LEFT OUTER JOIN Locations ON Locations.LocationId = [FlightVersionHistory].[StartedFromId]
	LEFT OUTER JOIN LocationsMap ON LocationsMap.[Name] = Locations.[Name]
	LEFT OUTER JOIN Locations as LocationsLanded ON LocationsLanded.LocationId = [FlightVersionHistory].[LandedOnId]
	LEFT OUTER JOIN LocationsMap as LocationsMapLanded ON LocationsMapLanded.[Name] = LocationsLanded.[Name]
	LEFT OUTER JOIN Pilots as [PilotsBetaler] ON [PilotsBetaler].PilotId = [FlightVersionHistory].[BetalerId]
	LEFT OUTER JOIN PilotsMap as [PilotsBetalerMap] ON [PilotsBetalerMap].[Name] = [PilotsBetaler].[Name]
```

##  ESTABLISH Physical Tables of the mapped data
For allowing the generation of data insert scripts from SQL Management studio

```sql
SELECT [FlightId]
      ,[Date]
      ,[Departure]
      ,[Landing]
      ,[LandingCount]
      ,[PlaneId]
      ,[PilotId]
      ,[PilotBackseatId]
      ,[StartTypeId]
      ,[StartedFromId]
      ,[LandedOnId]
      ,[TachoDeparture]
      ,[TachoLanding]
      ,[TaskDistance]
      ,[Description]
      ,[BetalerId]
      ,[StartCost]
      ,[FlightCost]
      ,[TachoCost]
      ,[LastUpdated]
      ,[LastUpdatedBy]
      ,[RecordKey]
      ,[Deleted] INTO [FlightsMappedTable] FROM [FlightsMapped] 

SELECT [FlightId]
      ,[Created]
      ,[State]
      ,[Date]
      ,[Departure]
      ,[Landing]
      ,[LandingCount]
      ,[PlaneId]
      ,[PilotId]
      ,[PilotBackseatId]
      ,[StartTypeId]
      ,[StartedFromId]
      ,[LandedOnId]
      ,[TachoDeparture]
      ,[TachoLanding]
      ,[Description]
      ,[BetalerId]
      ,[LastUpdated]
      ,[LastUpdatedBy]
      ,[Deleted] INTO [FlightVersionHistoryMappedTable] FROM [FlightVersionHistoryMapped] 
```

## SQL Management Studio Generate insert script

Export the data from FlightsMappedTable and FlightVersionHistoryMappedTable based on SQL Management Studio generate insert scripts data only. 
Replace FlightsMappedTable with Flights and FlightVersionHistoryMappedTable with FlightVersionHistory before running the script on the target database for the migration. 

## Eat cake 
Job done.