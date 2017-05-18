# Overview

The website consists of the [view](https://github.com/naturalistic/profitablemovie/blob/master/website/view.html) and the embedded [graph](https://github.com/naturalistic/profitablemovie/blob/master/website/graph.html)

## View

The view is a [Bootstrap 4.0](https://v4-alpha.getbootstrap.com/) template based of the Dashboard example in the docs. It provides a side bar which allows the user to select the graph they wish to view. An iframe contains the graph.html page and variables are passed by url query. As a template it contains the Golang template placeholders. These are replaced by the corresponding field of the view model.  

    {{ .FieldName }}

## Graph

The graph is a javascript stream graph based on the work of two authors [Will Turman](http://bl.ocks.org/WillTurman/4631136) and [Harry J. Stevens](https://bl.ocks.org/HarryStevens/c893c7b441298b36f4568bc09df71a1e). It is based on [D3](https://d3js.org/) has been modified to make use of the legend and tooltip in Harry Stevens graph, but making use of a data format similar to that of Will Turmans. The implementation is in the [scripts file](https://github.com/naturalistic/profitablemovie/blob/master/website/assets/js/scripts.js). 