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

3. Run the Rake task `mahonia:import:bepress_csv` with the location of the .csv file as the `filename` argument, as the user the application runs as, in order to have all of the environment settings the app expects. Like this:
```ruby
  # as app user
  bundle exec rake mahonia:import:bepress_csv['/home/user/example.csv'] 
```
[See this page for varying ways to supply arguments to Rake tasks](http://cobwwweb.com/4-ways-to-pass-arguments-to-a-rake-task)



## Batch metadata import 

## Batch file import

## Importing supplemental files

## Error handling 