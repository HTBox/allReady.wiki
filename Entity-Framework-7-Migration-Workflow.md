#Working with Migrations on AllReady

If you are going to be making changes to the database you'll need to make use of EF7 migrations. 

##Preparing to perform migrations

From the project directory at a command line, you will need to make sure that you are using the correct version of DNX:

    dnvm use 1.0.0-beta8

You'll also want to restore your packages as follows:

    dnu restore

## Adding migrations to the project
You will add migrations from the commandline as, at the moment, there are no tooling options in VS.  Typically a migration looks like so:

    dnx ef migrations add _IntentOfTheMigration_

## Suggested workflow
Before completing your pull request, we have found that it is easiest to avoid merge conflicts with the following steps. This ensures that your migration is created and executed in the correct order.

 - Delete your migration
 - Checkout and update master
 - Checkout your branch and rebase with master
 - Recreate your migration

## Brute Force Approach
If you get into a state where migrations won't work and your DB is out of sync (you may be getting things like `SqlAggregateException`) then this heavy-handed approach will get your branch into the desired state before you complete your pull request.

 - Checkout and update master.
 - Delete and recreate your database by re-running the app.
 - **Take a copy of the `AllReadyContextModelSnapshot.cs` file**
 - Checkout your branch and rebase with master
 - Delete your migration and **replace the model snapshot with the one from master**
 - Recreate your migration
 - **Run the app**



