Arising from the need to have a central, comprehensive baseline for object import, the [Darlingtonia](http://www.rubydoc.info/gems/darlingtonia) Importer was born. Darlingtonia is primarily intended for use in a Hyrax project. The Mahonia Importer was build on Darlingtonia and is a command-line operation, optimized for efficiency and speed. 

#### It requires:

- Configuration for the User account to be associated with Imports
- Configuration for the location of files to be ingested
- A .csv file containing rows of data from which to build Hyrax ETDs

#### It validates: 

- The format (well-formedness) of a .csv file
- The presence of data in each row
- The title and file_name properties in each row

#### How to use it

1. Edit [the application's .env file](https://github.com/curationexperts/mahonia/blob/master/.env#L6-L7) with the appropriate Mahonia user credentials. 

2. Edit [the application's .env file](https://github.com/curationexperts/mahonia/blob/master/.env#L8) with the directory in which all source files referenced in the .csv are located.

3. Run the Rake task `mahonia:import:bepress_csv` with the location of the .csv file as the `filename` argument. This command must be run as the user the application runs as, in order to have all of the environment settings the app expects. Like this:
```ruby
  # as app user
  bundle exec rake mahonia:import:bepress_csv['/home/user/example.csv'] 
```
See this page for [varying ways to supply arguments to Rake tasks](http://cobwwweb.com/4-ways-to-pass-arguments-to-a-rake-task)

## Batch import: metadata and files 

The Importer expects a csv's row to contain all of the information its new ETD requires, including certain BePress metadata properties like title, publication date, subject, degree name, as well as its files and embargo dates, where appropriate. The Importer will ingest files from its configured `IMPORTER_FILE_PATH`. 

A csv can contain multiple rows. An ETD will be created for each valid row; multiple rows will create a batch import. 

## Error handling 

Import and record-level information and errors are sent to STDOUT, as error and info streams. The user running the Import command can then handle the output in any manner they prefer. 

Error and info events are logged with as much data as was available, including record ids and file names with line numbers where errors occurred, if possible. 

Record-level validation errors are logged but do not stop Imports, but a MalformedCSVError will. Runtime errors, or otherwise unexpected errors, are logged and then re-raised, to allow for further handling. See [Darlingtonia error handling](https://github.com/curationexperts/darlingtonia/commit/fcb323367cf17f8113e8577f249751563984f606) for further detail.