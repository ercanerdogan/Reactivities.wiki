In this application I used;
* .Net Core 3.1 version
* EF Core 3.1 version
* Node.Js 12.18.2
* Sqlite
* React 16

_My IDE was Visual Studio Code when I developed this project_


Entity Framework add migration operations via command line

: `dotnet ef migrations add InitialDatabase -p .\Persistence\ -s .\API\`

_if dotnet ef tool isn't installed on your system you should install this tool firstly_

_Here you go_ : `dotnet tool install --global dotnet-ef` 

_update-database migrations via dotnet ef tool `dotnet ef database update`

_P.S. this command isn't necessary for our project because we are checking this at program.cs before the project run. You can see this in program.cs_