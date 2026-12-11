Use the Import Set API rather than the Table API when data should go through a transform map: coalescing (updating existing records rather than creating duplicates), field mapping and transform scripts are applied as they are for imports in the platform.  
Staging tables are often used as a way for importing data and creating transform maps into other tables.  
As an example, I have a CSV with 10 fictional movies and their key properties.  
In servicenow I have a  staging table, or import table called 'u_moviesimport' with a transform map which loads that data into a table with different column headings called 'u_custom_demo_table':

```powershell
$Movies = import-csv -Path "C:\temp\movies.csv"
$Imports = ForEach($Movie in $Movies){
    $MovieProperties = @{
        u_title = $Movie."Movie Title"
        u_director = $Movie.Director
        u_actor = $Movie."Lead Actor"
        u_genre = $Movie.Genre
    }
    New-SNOWImport -table "u_moviesimport" -properties $MovieProperties
}
$Imports.result | Group-Object status | Select Count, Name

# OUTPUT:
Count Name
----- ----
    2 inserted
```

`New-SNOWImport` also supports the batching method shown above.

Multiple records can also be sent in a single call with `-Records` (insertMultiple). Transforms for these run asynchronously by default:

```powershell
$Records = Import-Csv -Path "C:\temp\movies.csv" | ForEach-Object {
    @{ "Title" = $_."Movie Title"; "Director" = $_.Director }
}
New-SNOWImport -Table "u_moviesimport" -Records $Records
```

The transform result for a staging record can be checked with `Get-SNOWImport -Table "u_moviesimport" -Sys_ID "<staging record sys_id>"`.

Things to know:
- `-Records` (insertMultiple) keys are column labels by default (e.g `"User ID"` rather than `user_id`), set in the staging table's Insert Multiple record (sys_rest_insert_multiple). Fields that do not match are skipped without an error.
- `-Records` transforms run asynchronously, the response only says the records were loaded. ServiceNow's "Import Set Transformer" scheduled job transforms loaded import sets about once a minute, check progress with `Get-SNOWObject -Table sys_import_set -Sys_ID $Import.import_set_id -Fields state` (loaded, processed). If import sets stay "Loaded", check the job is not stuck in Running (System Scheduler > Scheduled Jobs).
- The transform map decides which fields identify a record (coalesce). For example the demo `imp_user` User transform coalesces on email, so records without one fail with "coalesce values not present".
- `-MultiImportSetID` (the `multi_import_set_id` of an earlier response) adds the records to that multi import set, `-RunAfter` (an `import_set_id`) transforms them after that import set completes.
