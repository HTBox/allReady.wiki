Development Installation Instructions for allReady 
======================================

This installation guide was built and tested for Mac OS X Sierra with the latest updates as of March 20th 2017 and should work with future version of Mac OS X.

Required Dependencies
---------------------
- Homebrew
- Dotnet Core SDK
- Microsoft SQL Server\*
- Docker\*
- Git
- NodeJS/NPM
- Bower

\* Microsoft SQL Server and its dependencies are optional if you choose to use a database hosted using Microsoft Azure

--------------------------------------------

Installing Homebrew
---------------------

To determine if Homebrew is already installed, check in the /usr/local directory for a folder called 'Homebrew'

For instructions on how to install Homebrew see their website [here](https://brew.sh/)


Installing .NET Core SDK
--------------------------

Instructions to install the .NET Cored SDK on Mac OS X can be found [here](https://www.microsoft.com/net/core#macos)

Follow all instructions including the steps to compile some test code to verify everything is configured correctly.


Setting up a SQL Server database
--------------------------------

### Option 1: Installing SQL Server locally

**To install Microsoft SQL Server locally your machine must have at least 3.25 gigabytes of RAM. If your machine has <= 3.25 GB of RAM you will not be able to install Microsoft SQL Server using this guide.**

<fill me in>

#### Install SQL Server command line tools

You can install the SQL Server commandline tools with the following commands:

<fill me in>

### Option 2: Using Microsoft Azure to host a SQL Server DB for you
Create a free trial Microsoft Azure account at https://azure.microsoft.com/en-us/free/

After creating an account and subscribing to the freetrial service navigate to the Microsoft Azure portal. 

From the portal you can click on New(green plus sign) > Databases > SQL Database and begin to create the allReady database. 

You can name your database whatever you'd like however for this guide we will be calling it 'allReadyDev'. When creating the database you will create a server for the database as well. Be sure to remember what your servername is as well as the admin account username and password. 

After creating the database and server it will be deployed and you will then be able to access it. 



Installing NodeJS and NPM
--------------------------

With Homebrew already installed execute the following command to install NodeJS and NPM: 

```bash
brew install node
```

Installing Bower
----------------

With NPM already installed execute the following command to install Bower

```bash
npm install -g bower
```

Building allReady
=================

### Get the code
To set up the allReady development environment you will need to get the code from github. If you plan to contribute to allReady you can first fork the repository so that you have your own personal copy of the codebase to work with. You can either choose to download your fork or a branch from the main repository. 

If you do not have Git installed, you can download and install from [here](https://git-scm.com/download/mac)


### Download Source

To download the source code, clone the repo with the following command:

```bash
git clone <URL to repo>
```

### Buidling the Web-app

After getting the code you can begin by restoring the project.

Navigate into the top-level directory of the repo and complete a restore with the following command:

```
cd AllReady
dotnet restore
```

Now build the webapp:

```
cd ../Web-App/AllReady
dotnet build
```


## Setup the DB hosted locally

The connection string to the database needs to be tweaked in order to
point at our SQL Server database.

Note that SQL Server on Linux doesn't have integrated security, so you
will need to create and specify a user to login to the DB with.

To log into the Server Admin account (SA) use the password that you created when you installed SQL Server and ran the setup script.

If you set up SQL Server for Linux, run the `sqlcmd` program and
create a login and a user and give that user `CREATE DATABASE`
permissions:

```
/opt/mssql-tools/bin/sqlcmd -U SA 
1> create login AllReadyAdmin with password = 'p4ssw0rd!';
2> go
1> create user AllReadyAdmin for login AllReadyAdmin;
2> go
1> grant create database to AllReadyAdmin;
2> go
```

While in allready/AllReadyApp/Web-App/Allready:

Create a file locally called `config.Development.json` containing:

```
{
  "Data": {
    "DefaultConnection": {
      "ConnectionString": "Server=localhost;Database=AllReady;User ID=AllReadyAdmin;Password=p4ssw0rd!;MultipleActiveResultsets=true;"
    },
    "HangfireConnection": {
      "ConnectionString": "Server=localhost;Database=AllReady;User ID=AllReadyAdmin;Password=p4ssw0rd!;MultipleActiveResultsets=true;"
    }
  }
}
```

Note we're using the `Development` environment so we'll need to prefix our commands with
`ASPNETCORE_ENVIRONMENT=Development`


## Setup the DB hosted using Microsoft Azure

The connection string to the database needs to be tweaked in order to
point at our SQL Server database.

While in allready/AllReadyApp/Web-App/Allready:

Create a file locally called `config.Development.json` containing:

```
{
  "Data": {
    "DefaultConnection": {
      "ConnectionString": "Server=<location of azure server>;Database=AllReadyDev;User ID=<AdminLogin>;Password=<AdminPassword>;MultipleActiveResultsets=true;"
    },
    "HangfireConnection": {
      "ConnectionString": "Server=<location of azure server>;Database=AllReadyDev;User ID=<AdminLogin>;Password=<AdminPassword>;MultipleActiveResultsets=true;"
    }
  }
}
```

Note we're using the `Development` environment so we'll need to prefix our commands with
`ASPNETCORE_ENVIRONMENT=Development`

Additionally, be sure to add a rule to the firewall settings for the azure DB to allow the ipaddress of the machine you are running allready on. 

## Building NPM and Bower packages

From within `./AllReadyApp/Web-App/AllReady/` run:

```bash
npm install
bower install
```

## Running the web-app

Now, from within allready/AllReadyApp/Web-App/Allready run the app with:

```
ASPNETCORE_ENVIRONMENT=Development dotnet run
```

Setting the environment variable `ASPNETCORE_ENVIRONMENT=Development` gives us more useful error messages in the app for diagnosis during development.

## Troubleshooting

### Central Standard Time issue

If you are getting errors such as:

> The time zone ID 'Central Standard Time' was not found on the local computer.

then try running a find and replace on the code, with
`Central Standard Time` being replaced to `GMT`.
This is just a temporary fix until the main repo is updated
to resolve this issue.

### Bad CSS

If your front-end dependencies seem mangled, from within the ./AllReadyApp/Web-App/AllReady/:

```
npm install
bower install
gulp clean
gulp min
```

### Errors and exceptions stating 'The keyword 'integrated security' is not supported on this platform.'

Be sure that when you try to run the web application from the command line you prefix all commands with `ASPNETCORE_ENVIRONMENT=Development` so that your config.Development.json file is read and loaded. In that file the credentials that you supplied are used to connect to the database which is required when accessing a SQL server DB from linux. 