> [Wiki](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-Home) ▸ **Cookbook**

Examples for creating and downloading images via the [ERDDAP Make A Graph API](https://dev-gliders.ioos.us/erddap/tabledap/documentation.html#GraphicsCommands) using [erddapgraph](https://github.com/kerfoot/erddapgraph)

# Contents
+ [Create a TabledapPlotter Instance](#instantiation)
+ [Setting and Viewing Graphics Commands](#graphics-commands)
+ [Setting and Viewing Constraints](#constraints)
+ [Time-Series Plots](#time-series)
+ [Profile Plots](#profiles)
+ [Download the Requested Image](#download-image)
+ [Display the Downloaded Image](#show-image)

## Instantiation

The [TabledapPlotter]() class represents a connection to an ERDDAP data server. An instance of the class is created by importing the class and specifying a valid ERDDAP server:

    > from erddapgraph.tabledap import TabledapPlotter

    > erddap_url = 'https://gliders.ioos.us/erddap'
    > plotter = TabledapPlotter(erddap_url)
    > plotter
    <TabledapPlotter(server=https://gliders.ioos.us/erddap, image_type=png, num_datasets=1370)>
    
The instance connects to the specified ERDDAP server and fetches all data sets on the server.  The default image response type is __png__ and can be changed using the plotter.[image_type](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#image_type) property. Available image types are listed in the plotter.[image_types](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation/#image_types) property.

You can establish a connection to a new server by specifying either a valid ERDDAP server url __or__ the name of any servers contained in the [erddapy server shortcuts](https://ioos.github.io/erddapy/erddapy.html). The list of available servers can be accessed using:

    > from erddapy import servers
    > from pprint import pprint as pp
    > pp(servers)

If the url does not begin with 'http', then it is assumed that it is a shortcut server name contained in the [erddapy servers module](https://ioos.github.io/erddapy/erddapy.html).

Once created, you must specify a valid __datasetID__ contained on the server:

    > plotter.dataset_id = 'ru29-20221116T1326'

The [info](https://gliders.ioos.us/erddap/info/ru29-20221116T1326/index.htmlTable) url is fetched and the list of available variables in the data set is stored in the plotter.[dataset_variables](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation/_edit#dataset_variables) property.  Subsequent image requests must use variables that are contained in this list.

Now that we have an instance of the class connected to an existing ERDDAP server and have specified the __datasetID__, we can begin to configure image request urls.  We still need to do the following to create an image request, send it to the ERDDAP server and download the resulting image

1. Configure the graphing parameters for the plot type we want
2. Set any constraints on the selected data to be plotted
3. Specify the variables to plot
4. Build the image request
5. Send the request to the ERDDAP server and download the resulting image

The following abbreviated examples use this pattern to create and download an image from the ERDDAP server.  More detailed and commented versions of these examples are available in the [examples directory](https://github.com/kerfoot/erddapgraph/tree/main/examples).
 
## Graphics Commands

## Constraints

## Time Series

## Profiles

## Show Image