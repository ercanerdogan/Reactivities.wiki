In this application I used;
* .Net Core 3.1 version
* EF Core 3.1 version
* Node.Js 12.18.2
* Sqlite
* React 16


Entity Framework add migration operations by command line

: `dotnet ef migrations add InitialDatabase -p .\Persistence\ -s .\API\`

_if dotnet ef tool isn't installed on your system you should install this tool firstly_

_Here you go_ : `dotnet tool install --global dotnet-ef` 