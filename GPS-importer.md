## About

GPS importer is a tool for importing jump profile to Paralog database. Currently GPS data in NMEA and Flysight format are supported.

## Use

``paralog-gps --database=db.pmz --input-file=gps-data.txt --type=flysight --jump-number=1234``

As a result, jump 1234 in your logbook has a GPS profile attached to it. This works even if you don't have a GPS logger license for your Paralog.