## Time recording

The new system is at
`https://wiki-bioinformatics.thecrick.org/~kellyg/tickets/record.php?id=XXX`
where you will need to change the `XXX` with your CAMP
username. Initially it will probably have no entries, as it needs to
be [seeded](#seeding-tour-timesheet-with-active-projects) with your active projects.

Time recording is done on a daily/weekly basis. Once up and running,
it will remember which day you last filled in _some_ time for (not
necessarily a whole day).  If that day was more than a whole working
week ago, then it will ask for 36-hours worth of time. Otherwise it
will ask for day-by-day increments. You can navigate time using the
arrows either side of the title.

You should be able to see a predefined list of projects common to all
of us (Annual leave, Bank holiday, training etc) if you select the
"Show generic projects" checkbox.

To start allocating time in the shown period, select the checkbox
corresponding to the project you want. Some projects have a default
amount of time, so when you select them they will auto-fill with that
default and indicate that with a padlock symbol. But most projects
will not have a default, and will initially auto-populate the number
of hours to cover the total amount of time remaining. As you select
more projects, they will share the time evenly.

If you want to specify the actual amount of time, you can edit the
hour box, or use the spinners to increment it.  It will then become
fixed (padlock symbol) and not auto-calculate to achieve the full
balance (and any remaining unfixed projects will readjust to
accomodate this).

When the total number of hours is less than the 'required' value the
buttons turn red (this is only possible when there are no 'floating'
projects left, and all have padlocks on them). Green indicates that
you've filled in the quota, and amber indicates an excess of hours.
Any status is fine.  Once you are happy with the hours, your need to
press submit - at which point the page will refresh with the next page
that might need to be filled in, but you can obviously stop at that
point.

Time periods can be revisited retrospectively and editied. For
Finance, weeks contained within a month a periodically collected, so
any changes made after the monthly report won't propogate back to
Finance.

## Seeding your timesheet with active projects

It is suggested to create an alias in your `~/.bashrc` file to make it
easy to interact with the timesheets from CAMP. Please insert the
following line:


```bash
alias ts='make -f /camp/stp/babs/working/time/makefile'
```

Now in any directory, you should be able to type `ts` and get basic
help. The main option is, when in a directory that conforms to our
usual
`/camp/stp/babs/working/uid/projects/lab/scientist.name/project_title`
format, to type `ts init code=XXXXX` which will create a `.babs` file
in that directory, and tell the database that it exists. It's
important to change the `XXXXX` to the relevant code that should be
charged, as there is no way to infer this otherwise.

`ts toggle` will hide/show the project (in your current working
directory) from your timesheet to reduce clutter - the `.babs` file
will remain.

