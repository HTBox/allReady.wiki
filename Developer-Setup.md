As we move to support cross platform development on .NET Core all developers will need to ensure they have the proper SDK version. Existing developers who have worked with the project before will need to follow the steps below. New developers will also need to ensure they have the SDK but shouldn't have to worry about steps 4 to 6.

**Steps for .NET Core version**

1. Visit https://www.microsoft.com/net/download/core#/current and download the latest LTS SDK for your platform - Currently 1.0.3

2. Install the SDK

3. Open the AllReady Solution

4. Clean the solution

5. Perform a nuget package restore either through VS or if you prefer using dotnet restore

6. Build and run the application

**Possible issues**
In some cases; things can get a bit messed up in VS and even with a clean, things are left around. If you have any problems, try a fresh clean and then navigate to the project folder and delete the obj and bin folders manually. Then run a nuget restore and rebuild the solution.

## Running on Linux

Please see [[Running on Linux]] for advice on getting set up on Linux.