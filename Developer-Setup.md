As we move to support cross platform development on .NET Core all developers will need to ensure they have the proper SDK version. Existing developers who have worked with the project before will need to follow the steps below. New developers will also need to ensure they have the SDK but shouldn't have to worry about steps 4 to 6.

**Steps for .NET Core version**

1. [Download](https://www.microsoft.com/net/download/core#/lts) and install the Long Term Support (LTS) version of the SDK (_currently 1.0.3_) for your platform.

2. [Download](http://download.microsoft.com/download/6/D/8/6D8381B0-03C1-4BD2-AE65-30FF0A4C62DA/TS2.1-dev14update3-20161206.2/TypeScript_Dev14Full.exe) and install _TypeScript 2.1.4_ for Visual Studio 2015.

3. Open the AllReady Solution

4. Clean the solution

5. Perform a nuget package restore either through VS or if you prefer using dotnet restore

6. Build and run the application

**Possible issues**
In some cases; things can get a bit messed up in VS and even with a clean, things are left around. If you have any problems, try a fresh clean and then navigate to the project folder and delete the obj and bin folders manually. Then run a nuget restore and rebuild the solution.

## Running on Linux

Please see [[Running on Linux]] for advice on getting set up on Linux.

## Running on a Mac

**Prerequisites:**
* DotNetCore SDK
* Microsoft Sql Server
    * The easiest way to install this on a Mac is to use docker. Installation instructions can be found [here](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-setup-docker)
* NodeJS / NPM
* Bower
    `npm install -g bower`

**Getting Started:**

1. Download the source code.
2. Find and open `./AllReadyApp/Web-App/AllReady/config.json`. Then look for the following Json properties:

    ````
    "DefaultConnection": {
      "ConnectionString": "Server=(localdb)\\MSSQLLocalDB;Database=AllReady;Integrated Security=true;MultipleActiveResultsets=true;"
    },
    "HangfireConnection": {
      "ConnectionString": "Server=(localdb)\\MSSQLLocalDB;Database=AllReady;Integrated Security=true;MultipleActiveResultsets=true;"
    },
````

    The ConnectionString needs to be updated so it can connect to your Sql Database. If you followed the instructions above to install Sql Server using Docker, then you can replace you're connection string to the following: `"Server=localhost;Database=AllReady;User=sa;Password=<YourStrong!Passw0rd>;MultipleActiveResultsets=true;"`

3. Point a terminal window to the following path within the repository: `./AllReadyApp/Web-App/AllReady/`
    * Install NPM packages using `npm install`
    * Install Bower packages using `bower install`
    * Restore NuGet packages using `dotnet restore`
    * Run the application using `dotnet run`

4. Open a browser and navigate to [http://localhost:5000](http://localhost:5000)