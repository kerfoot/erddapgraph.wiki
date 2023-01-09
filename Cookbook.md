> [Wiki](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-Home) ▸ **Cookbook**

Examples for creating and downloading images via the [ERDDAP Make A Graph API](https://dev-gliders.ioos.us/erddap/tabledap/documentation.html#GraphicsCommands) using [erddapgraph](https://github.com/kerfoot/erddapgraph)

# Contents
+ [Create a TabledapPlotter Instance](#instantiation)
+ [Time-Series Plots](#time-series)
+ [Profile Plots](#profiles)
+ [Download the Requested Image](#download-image)
+ [Display the Downloaded Image](#show-image)

## Instantiation

The [TabledapPlotter]() class represents a connection to an ERDDAP data server. An instance of the class is created by importing the class and specifying a valid ERDDAP server:

    > import logging
    > from erddapgraph.tabledap import TabledapPlotter

    > erddap_url = 'https://gliders.ioos.us/erddap'
    > plotter = TabledapPlotter(erddap_url)
    > plotter
    <TabledapPlotter(server=https://gliders.ioos.us/erddap, image_type=png, num_datasets=1370)>
    
The instance connects to the specified ERDDAP server and fetches all data sets on the server.  The default image_type (response) is __png__ and can be changed using the [plotter.image_type](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation/_edit#image_type) property. Available image types are found in [plotter.image_types]().

New servers can be connected to by specifying either a valid ERDDAP server url (beginning with 'http') __or__ the name of any server contained in the [erddapy server shortcuts](https://ioos.github.io/erddapy/erddapy.html). The list of available servers can be accessed using:

    > from erddapy import servers
    > from pprint import pprint as pp
    > pp(servers)

If the url does not begin with 'http', then it is assumed that it is a shortcut server name contained in the erddapy 

Once created, you must specify a valid __datasetID__ contained on the server:

    > plotter.dataset_id = 'ru29-20221116T1326'

The [info](https://gliders.ioos.us/erddap/info/ru29-20221116T1326/index.htmlTable) url is fetched and the list of available variables in the data set is stored in the [dataset_variables property](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation/_edit#dataset_variables).  Subsequent image requests must specify variables that are contained in this list.

    

## Time Series

## Profiles

## Download Image

## Show Image