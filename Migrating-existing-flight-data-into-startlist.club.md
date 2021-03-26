# Migrating existing flight data into startlist.club

## From startlist.club project to startlist.club project

### Importing resources that are not present
Start from the Flights table and evaluate all required references you will need to map into for migrating flights. 

#### Pilots 
Generating insert script and hand editing so you remove the id an change the clubid, or remove potential existing pilots. 

#### Planes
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

### Creating target mapping tables for flights related tables
Operating with the below approach lets you import the map data to the source database for later generating the flight insert scripts including the business key of the target system. 
On the way custom editing can take place if required for cleaning the mapping data (type differences in pilot names or locations)

```sql
    DECLARE @fields VARCHAR(max); SET @fields = '[ClubId],[Name],[LocationId]' -- your fields, keep []
    DECLARE @table VARCHAR(max); SET @table = 'Clubs' -- your table

    DECLARE @Sql VARCHAR(max)
    SET @Sql = 'DECLARE @s VARCHAR(MAX)
    SELECT @s = ISNULL(@s + '' UNION '', ''INSERT INTO ' + @table + 'Map(' + @fields + ')'') + CHAR(13) + CHAR(10) +
    ''SELECT '' + ' + REPLACE(REPLACE(REPLACE(@fields, ',', ' + '', '' + '), '[', ''''''''' + CAST('),']',' AS VARCHAR(max)) + ''''''''') +' FROM ' + @table + '
    PRINT @s'
    --PRINT @Sql
    EXEC (@Sql)
    GO
    DECLARE @fields VARCHAR(max); SET @fields = '[PlaneId],[Registration]' -- your fields, keep []
    DECLARE @table VARCHAR(max); SET @table = 'Planes' -- your table

    DECLARE @Sql VARCHAR(max)
    SET @Sql = 'DECLARE @s VARCHAR(MAX)
    SELECT @s = ISNULL(@s + '' UNION '', ''INSERT INTO ' + @table + 'Map(' + @fields + ')'') + CHAR(13) + CHAR(10) +
    ''SELECT '' + ' + REPLACE(REPLACE(REPLACE(@fields, ',', ' + '', '' + '), '[', ''''''''' + CAST('),']',' AS VARCHAR(max)) + ''''''''') +' FROM ' + @table + '
    PRINT @s'
    --PRINT @Sql
    EXEC (@Sql)
    GO
    DECLARE @fields VARCHAR(max); SET @fields = '[PilotId],[Name],[ClubId]' -- your fields, keep []
    DECLARE @table VARCHAR(max); SET @table = 'Pilots' -- your table

    DECLARE @Sql VARCHAR(max)
    SET @Sql = 'DECLARE @s VARCHAR(MAX)
    SELECT @s = ISNULL(@s + '' UNION '', ''INSERT INTO ' + @table + 'Map(' + @fields + ')'') + CHAR(13) + CHAR(10) +
    ''SELECT '' + ' + REPLACE(REPLACE(REPLACE(@fields, ',', ' + '', '' + '), '[', ''''''''' + CAST('),']',' AS VARCHAR(max)) + ''''''''') +' FROM ' + @table + '
    PRINT @s'
    --PRINT @Sql
    EXEC (@Sql)
    GO
    DECLARE @fields VARCHAR(max); SET @fields = '[LocationId],[Name]' -- your fields, keep []
    DECLARE @table VARCHAR(max); SET @table = 'Locations' -- your table

    DECLARE @Sql VARCHAR(max)
    SET @Sql = 'DECLARE @s VARCHAR(MAX)
    SELECT @s = ISNULL(@s + '' UNION '', ''INSERT INTO ' + @table + 'Map(' + @fields + ')'') + CHAR(13) + CHAR(10) +
    ''SELECT '' + ' + REPLACE(REPLACE(REPLACE(@fields, ',', ' + '', '' + '), '[', ''''''''' + CAST('),']',' AS VARCHAR(max)) + ''''''''') +' FROM ' + @table + '
    PRINT @s'
    --PRINT @Sql
    EXEC (@Sql)
    GO
    DECLARE @fields VARCHAR(max); SET @fields = '[StartTypeId],[Name],[ClubId]' -- your fields, keep []
    DECLARE @table VARCHAR(max); SET @table = 'StartTypes' -- your table

    DECLARE @Sql VARCHAR(max)
    SET @Sql = 'DECLARE @s VARCHAR(MAX)
    SELECT @s = ISNULL(@s + '' UNION '', ''INSERT INTO ' + @table + 'Map(' + @fields + ')'') + CHAR(13) + CHAR(10) +
    ''SELECT '' + ' + REPLACE(REPLACE(REPLACE(@fields, ',', ' + '', '' + '), '[', ''''''''' + CAST('),']',' AS VARCHAR(max)) + ''''''''') +' FROM ' + @table + '
    PRINT @s'
    --PRINT @Sql
    EXEC (@Sql)

    GO
```
