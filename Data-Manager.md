# Overview

The [data manager](https://github.com/naturalistic/profitablemovie/blob/master/datamanager/datamanager.go) supports the operation of the [main executable](https://github.com/naturalistic/profitablemovie/wiki/Main-Executable) by providing two public methods Update Data and Import Movies.

## Update Data
The update data method accepts the filename of a data file. If it recognises the file name it checks if the file exists and how old it is. If the file doesn't exist or is older than the expiry specified in the [config file](https://github.com/naturalistic/profitablemovie/blob/master/config.json) then it will perform the required query against the Elastic cluster specified in the config. It will then generate a new JSON data file in the path specified in the config. 

## Import Movies
The import movies method accepts the filepath of the [movies dataset](https://github.com/naturalistic/profitablemovie/blob/master/movie_metadata.csv) to import into Elastic. The method connects to Elastic and will automatically create the index if it does not exist. If the index already exists the 'overwrite' parameter controls whether the existing index is overwritten (if false it is appended to). Once the index has been created all movies in the dataset are imported into the Elastic index. 