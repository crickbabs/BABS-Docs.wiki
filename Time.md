
## Time recording

The new system is at
`https://wiki-bioinformatics.thecrick.org/~kellyg/tickets/record.php?id=XXX`
where you will need to change the `XXX` with your CAMP
username. Initially it will probably have no entries, as it needs to
be [seeded](#seeding-your-timesheet-with-active-projects) with your active projects.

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

If you would like to record time for a custom or development based project
you can create a folder that mimics the directory structure of a standard
project like below, `cd` into it and use `ts init code=10002`:

```bash
/camp/stp/babs/working/<USERNAME>/projects/babs/<YOUR.NAME>/<PROJECT_NAME>/
```

`ts toggle` will hide/show the project (in your current working
directory) from your timesheet to reduce clutter - the `.babs` file
will remain.

## Tickets

As soon as scientists approach us with an idea for work, we should
encourage them to generate a ticket so that we can charge for any work
we do carry out, and that we are able to inform the relevant PI. The
suggested approach is
[https://wiki-bioinformatics.thecrick.org/~kellyg/tickets/index.php](https://wiki-bioinformatics.thecrick.org/~kellyg/tickets/index.php). We
can limit the options they have to fill in by providing a custom URL
with a query string appended to the address, of the form
`?lab=behrensa&id=kellyg&type=stats`.

We can email such an address to any Crick scientist (preferred) or
fill it out ourselves, and once they have filled it in, it sends an
email to the scientist and the selected bioinformatician, and creates
a precursor to the required `.babs` file we'll need later on to track
time.

You can see tickets that are currently waiting specifically for you by
`ts tickets`. If there's only one, you can create the suggested
project directory by `ts mkdir` - if you've a backlog of tickets, `ts
mkdir hash=XXX` where `XXX` is enough of start of the hash shown by
`ts tickets` to identify which one you want. It will populate this
directory with the relevant `.babs` file, so if you are happy with the
auto-generated path it should be all you need to get started. If
there's no ticket for you, it's possible that it assigned to another
bioinformatician. 'bioinformatics' and 'biostatistics' results in an
email being sent to a group of people, so if you are claiming it, you
can see it via e.g. `ts tickets USER=bioinformatics` and then claim it
for yourself via `ts claim USER=bioinformatics hash=XXX` (hash
optional if there's only one ticket, as usual, and you can add a
`me=ZZZ` option to donate it to person Z.)

Similarly you can create the `.babs` file by `ts grab` - again with
any necessary `hash=XXX` to uniquely identify which ticket. It will
create it in the current directory, so should be used instead of
`mkdir` when you're not happy with the default path and you've cd'ed
to somewhere you want the project to live. You can alternatively use the
`mkdir` option and move it afterwards.  Either way, the 'path'
attribute in the `.babs` file will be outdated - it doesn't matter but
you might want to edit it to reflect the actual location.

For projects with multiple timecodes, it's possible to edit the
`.babs` file manually, so instead of `  Code: 99999` you can have
`  Code: core=99999,grant=12345`. This will create two entries on the
webpage, with 'core' and 'grant' being temporarily suffixed to the
project title.

## Templates

`ts mkdir` also has the option to populate the project directory with
a pre-existing template, defined by the project type selected when the
ticket was created. If you want to enable this, you need to set a
couple of environment variables in your `.bashrc` file:

```
export EMAIL=firstname.lastname@crick.ac.uk # optional
export repos_config=/full/path/to/file/described/below
```

and also create the file that contains pointers to the different
templates.  This file needs to be of the format:

```
repo_rnaseq = git@github.com:crickbabs/RNASeq-DESeq.git
repo_bioinf = /camp/.../my_template/.git
```

so a list of assignments of the format repo__type_ where _type_ is one
of the types listed in
`/camp/stp/babs/www/kellyg/public_html/LIVE/tickets/types.json` and
the right hand side is a pointer to either a github repo or a local
git folder. 

Technical note - once the repository is cloned into the directory, if
it contains a makefile, then `make config` is run. The above rnaseq
template contains a makefile whose config recipe creates links to asf
files, and auto-fills a DESCRIPTION file, so that the analysis is easy
to turn into an R package. The 'origin' of the github is also removed,
to prevent project-specific changes being propagated back to the
generic template. So if you have a script new.sh that you always copy 
and run on project initiation, then a repository containing that script
and the simple makefile 

```
config:
	./new.sh
```

will achieve this.


