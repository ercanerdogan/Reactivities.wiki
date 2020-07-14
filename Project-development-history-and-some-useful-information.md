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

--- create-react-app

If you were run the create-react-app command but you still don't have necessary files and folders (like src or public folder) you should check for installed create-react-app.

for fixing this issue :

    1.npm rm -g create-react-app
    2.npm install -g create-react-app
    3.npx create-react-app <my-app>

for more detail : https://github.com/facebook/create-react-app/issues/8088 