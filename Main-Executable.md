# Overview

The [main executable](https://github.com/naturalistic/profitablemovie/blob/master/main.go) has two main modes of operation; as a web server and a load data mode. 

### Web Server Mode

When the executable is run without parameters it will begin hosting a website on port 80. When it receives a request for a page, it checks if it has a matching [page](https://github.com/naturalistic/profitablemovie/tree/master/pages). If it does, it applies the page to the [template](https://github.com/naturalistic/profitablemovie/blob/master/website/view.html) to generate the final html file. When a page is requested the corresponding data file is updated via. the [data manager](https://github.com/naturalistic/profitablemovie/wiki/Data-Manager). Static files such as resources and scripts are provided by a file server responding to requests in the website folder.

    ./profitablemovie

### Load Data Mode

If the executable is called with the 'loaddata' parameter, it will attempt to load the [movies dataset](https://github.com/naturalistic/profitablemovie/blob/master/movie_metadata.csv) into the Elastic cluster specified in the [config file](https://github.com/naturalistic/profitablemovie/blob/master/config.json). The optional parameter 'overwrite' will delete any existing indexes with the same name. 

    ./profitablemovie -loaddata=movie_metadata.csv -overwrite
