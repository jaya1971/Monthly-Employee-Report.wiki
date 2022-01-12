Monthly Employee Report

We had a request to distribute email reports to our managing directors that contain employee information from the offices they oversaw.  Employee report was to contain:
1. New hires in the month prior to triggering the report.
2. Birthdays in the month when the report is triggered.
3. Anniversaries for employees that had more than a year with the company in that month.
4. Any title changes that may have occurred in the previous month.

This data sits in two main places.  Most of the user info is kept in active directory but title changes, if they've modified in the last month is kept in Active Directory metadata.  

To start off, two SQL tables were created to hold active users from AD and the other with title changes from AD Metadata.  THe reason for this method was to leverage sql syntax to find any user with title changes that belonged to the managing director's office domain.  For me, the queries returned a lot faster than trying to hit AD and Replication metadata at run time.  The tables are populated each evening.

The TitleChange script is what I use to update the SQL table with the current year's title info.  I didn't post the script for the active users because it's a pretty simple process and similar to the title table script.

The EmployeeReport file is the main script to trigger the email report.  It will import the CreateTable module and run.  The section at the very bottom of the EmployeeReport script will need to be structured for your office infrastructure.  It's the only part that is tedious to setup since we don't have a solid db or structure and is always changing.

Hope this is helpful!


