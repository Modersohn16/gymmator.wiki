Welcome to the gymmator wiki!

Project involved developing a functional backend system for a chain of gym facilities.

* [Security](https://github.com/Modersohn16/gymmator/wiki/Security)
* [Database Architecture](https://github.com/Modersohn16/gymmator/wiki/Database-Architecture)
* [Endpoint Documentation](https://github.com/Modersohn16/gymmator/wiki/Endpoint-documentation)
* [Testing](https://github.com/Modersohn16/gymmator/wiki/Testing)

## Instructions how to run project.
1. Download Visual Studio [link](https://visualstudio.microsoft.com/downloads/)
2. Download Project [link](https://github.com/Modersohn16/gymmator/tree/main/gymmator-main2-0-main)
3. Download required NuGet packages:
* Microsoft.Asp.Net.WebApi.Cors
* Microsoft.AspNetCore.Authentication.JwtBearer
* Microsoft.EntityFrameworkCore
* Microsoft.EntityFrameworkCore.Design
* Microsoft.EntityFrameworkCore.Sqlite
* Microsoft.EntityFrameworkCore.SqlServer
* Microsoft.EntityFrameworkCore.Tools
* Microsoft.VisualStudio.Web.CodeGeneration.Design
* Serilog
* Serilog.Sinks.Elasticsearch
* Swashbuckle.AspNetCore.Swagger
* Swashbuckle.AspNetCore.SwaggerGen
* Swashbuckle.AspNetCore.SwaggerUI
4. Generate testGymDB (database) by executing in Microsoft SQL Server Management Studio [CreateDBscript.sql](https://github.com/Modersohn16/gymmator/blob/main/CreateDBscript.sql) and then execute script [InitialData.sql](https://github.com/Modersohn16/gymmator/blob/main/InitialData.sql) to populate database with test data.
5. Adjust connection strings in appsettings.Development.json project file to your needs.



