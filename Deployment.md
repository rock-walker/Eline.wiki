## restore database from Code First:

just call in Package Console the next command:

_update-database -ProjectName EL.EntityModels_

***

The next one, if you want to start clear history of migrations:

_add-migration -Name ElinMigration -ProjectName EL.EntityModels -ConfigurationTypeName EL.EntityModels.Contexts._Migrations.Configuration_ (if needed)

then call again command "**update-database**".

