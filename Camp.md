## Storage Utilization
To get an overview of amount of stage taken up by project work
```bash
module load babstools
babstools space
```

For the `outputs` directory
```bash
du -d 2 -h /camp/stp/babs/outputs | sort -h
```

## Delivering Results
### Web Results
We can provide pages and webservices to scientists by placing html,
php or shiny apps in the filesystem under `/camp/stp/babs/www`. There
are three relevant locations relative to that (where `$uid` should be
replaced with your camp username):

* `$uid/public_html/LIVE/` for standard apache-served files (html, php,
  javascript, datasets...)
* `shiny/$uid/` for Crick-only shiny apps
* `$uid/public/LIVE/shiny` for public shiny apps

The apache-served files are visible both at
`https://shiny-bioinformatics.crick.ac.uk/~$uid/` and
`https://wiki-bioinformatics.crick.ac.uk/~$uid` the difference being
that the latter is only accessible for people on the Crick network,
the former being publically available. As they're serving the same
pages, the former URL should be disabled via a `.htaccess` file in any
subfolder that you wish not to make publically accessible. One way
would be to have the lines

```
RewriteCond %{HTTP_HOST} ^shiny [NC]
RewriteRule . - [F]
```

in the `.htaccess` file - this will redirect any public access on the
server beginning with the letters 'shiny' to a permission-denied page.
