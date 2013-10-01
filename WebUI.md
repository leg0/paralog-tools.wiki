## About

Web UI is a simple visualization tool for Paralog database. It was motivated by Paralog's limited ability to export data to human readable format. The Web UI uses the Paralog database as is.

## Installing

1. You need a machine that has a web server that is able to run CGI scripts and has python installed.
1. Copy contents of web-ui directory where you want your logbook to be served.
1. Copy your paralog file to the same directory, rename it ``db.xml.gz`` and then do ``gunzip db.xml.gz`` (or you can use the upload .pmz file feature).
1. Review the .py files and set the paths for upload directory and database directory.
1. Modify the logbook title (find YOUR NAME in index.html)
1. Compile module.ts. You need a [typescript](http://www.typescriptlang.org/) compiler to do that or you can paste the code in module.ts to http://www.typescriptlang.org/Playground/ and save the result to module.js.

* TODO: easier configuration
* TODO: easier install
* TODO: security - log in to upload database, etc. workaround - make upload non-executable, when not using it.