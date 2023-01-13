> [Wiki](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-Home) ▸ **Cookbook**

Examples for creating and downloading images via the [ERDDAP Make A Graph API](https://dev-gliders.ioos.us/erddap/tabledap/documentation.html#GraphicsCommands) using [erddapgraph](https://github.com/kerfoot/erddapgraph).  I also recommend reading the [official ERDDAP Restful API documentation](https://dev-gliders.ioos.us/erddap/tabledap/documentation.html#query) for a detailed discussion of creating requests.

# Contents
+ [Create a TabledapPlotter Instance](#instantiation)
+ [Viewing and Setting Graphics Commands](#graphics-commands)
+ [Graphics Commands Methods](https://github.com/kerfoot/erddapgraph/wiki/Implemented-ERDDAP-Make-A-Graph-Graphics-Commands)
+ [Viewing and Setting Constraints](#constraints)
+ [Time-Series Plots](#time-series)
+ [Profile Plots](#profiles)
+ [Maps](#maps)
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

1. Configure the graphing commands for the plot type we want
2. Set any constraints on the selected data to be plotted
3. Specify the variables to plot and build the image request
4. Send the request to the ERDDAP server and download the resulting image

The following abbreviated examples use this pattern to create and download an image from the ERDDAP server.  More detailed and commented versions of these examples are available in the [examples directory](https://github.com/kerfoot/erddapgraph/tree/main/examples).
 
## Graphics Commands

Graphics commands can be appended to a tabledap url in order to request an image from the ERDDAP server.  See the [official ERDDAP Graphics Commands Documentation](https://gliders.ioos.us/erddap/tabledap/documentation.html#GraphicsCommands) for detailed information. The syntax for these commands is a bit obscure and requires [character escaping](https://gliders.ioos.us/erddap/tabledap/documentation.html#PercentEncoded), making it tedious to build valid image request queries.  The goal of the TabledapPlotter class is to simplify this process by providing methods to set and change these graphics commands and then create valid, properly escaped queries used to request an image.  

The list of methods for modifying graphics commands can be found [here](https://github.com/kerfoot/erddapgraph/wiki/Implemented-ERDDAP-Make-A-Graph-Graphics-Commands).

Once a [connection to an ERDDAP server is created](), you can view the default graphics commands via the [plot_parameter](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#plot_parameters) property:

    > plotter.plot_parameters
     
    {'.bgColor=': '0xFFFFFFFF',
     '.color=': '0x000000',
     '.colorBar=': 'Rainbow2|C|Linear|||',
     '.draw=': 'markers',
     '.legend=': 'Bottom',
     '.marker=': '6|5',
     '.xRange=': '||true|Linear',
     '.yRange=': '||false|Linear'}

and individual graphics commands can be accessed via instance properties, i.e.:

    > plotter.color_bar
    'Rainbow2|C|Linear|||'

and the graphics command can be changed via the corresponding method ([set_color_bar()](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#set_color_bar)), i.e.:

    > plotter.set_color_bar('KT_thermal')
    > plotter.color_bar
    'KT_thermal|C|Linear|||'

and the [plot_parameters](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#plot_parameters) property is updated with the updated color bar graphics command:
   
    > plotter.plot_parameters
    {'.bgColor=': '0xFFFFFFFF',
     '.color=': '0x000000',
     '.colorBar=': 'KT_thermal|C|Linear|||',
     '.draw=': 'markers',
     '.legend=': 'Bottom',
     '.marker=': '6|5',
     '.xRange=': '||true|Linear',
     '.yRange=': '||false|Linear'}

In this case, the list of available color bars (loaded from the [tabledap-config.yml](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml) file), is found in the [color_bars](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#color_bars) property:

    > plotter.color_bars
    ['BlackBlueWhite',
     'BlackGreenWhite',
     'BlackRedWhite',
     'BlackWhite',
     'BlueWhiteRed',
     'BlueWideWhiteRed',
     'LightRainbow',
     'Ocean',
     'OceanDepth',
     'Rainbow',
     'Rainbow2',
     'Rainfall',
     'ReverseRainbow',
     'RedWhiteBlue',
     'RedWhiteBlue2',
     'RedWideWhiteBlue',
     'Spectrum',
     'Topography',
     'TopographyDepth',
     'WhiteBlueBlack',
     'WhiteGreenBlack',
     'WhiteRedBlack',
     'WhiteBlack',
     'YellowRed',
     'KT_algae',
     'KT_amp',
     'KT_balance',
     'KT_curl',
     'KT_deep',
     'KT_delta',
     'KT_dense',
     'KT_gray',
     'KT_haline',
     'KT_ice',
     'KT_matter',
     'KT_oxy',
     'KT_phase',
     'KT_solar',
     'KT_speed',
     'KT_tempo',
     'KT_thermal',
     'KT_turbid']

The current set of [plot_parameters](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#plot_parameters) can be reset to the defaults using the [reset_plot_parameters()](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#reset_plot_parameters) method:

    > plotter.reset_plot_parameters()
    plotter.plot_parameters 
    {'.bgColor=': '0xFFFFFFFF',
     '.color=': '0x000000',
     '.colorBar=': 'Rainbow2|C|Linear|||',
     '.draw=': 'markers',
     '.legend=': 'Bottom',
     '.marker=': '6|5',
     '.xRange=': '||true|Linear',
     '.yRange=': '||false|Linear'}

## Constraints

The ERDDAP API provides the concept of constraints which determine which rows of the data table are included in the results.  Constraints can be added to image requests to filter the data set prior to plotting the resulting rows.  Constraints are formed by specifying the variable, [operator](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#operators) and value.  Constraint values can be either a number or relative expression.  Current constraints are found in the [constraints](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#constraints) property.

For example, to remove all temperature values for which the temperature is less than 18 degrees Celsius:

    > plotter.add_constraint('temperature', '>=', 18)
    > plotter.constraints
      {'temperature>=': '18'}

Or, to include only records measured within the last 72 hours of the last measured record:

    > plotter.add_constraint('time', '>=', 'max(time)-72hrs')
    > plotter.constraints
      {'temperature>=': '18', 
       'time>=': 'max(time)-72hrs'}

## Time Series

Here's how we would plot a temperature time series for datasetID=ru29-20221116T1326 on the [IOOS National Glider Data Assembly Center ERDDAP Server](https://gliders.ioos.us/erddap).  The [complete and commented example](https://github.com/kerfoot/erddapgraph/blob/main/examples/download_timeseries.py) is in the [examples](https://github.com/kerfoot/erddapgraph/blob/main/examples) directory.

1. Connect to the Glider DAC server

        > from erddapgraph.tabledap import TabledapPlotter
        > erddap_url = 'https://gliders.ioos.us/erddap
        > plotter = TabledapPlotter(erddap_url)

2. Set the data set ID

        > dataset_id = 'ru29-20221116T1326'
        > plotter.dataset = dataset_id

3. Set the plotting parameters

        > plotter.set_color_bar('KT_thermal')
    
4. Build the image request by specifying the variables to plot

        > image_url = plotter.build_image_request('time', 'depth', 'temperature')

5. Set the image destination path

        > plotter.image_path = '/Users/kerfoot/code/erddapgraph/img'

6. Download the requested image

        > plotter.download_image('temperature_section.png')

Here's the image:

![Full temperature cross section](https://github.com/kerfoot/erddapgraph/blob/main/img/temperature_section.png)

Next, let's zoom in on the last 72 hours of temperature data:

1. Set a constraint

        > plotter.set_constraint('temperature', '>=', 'max(time)-72hours')

2. Change the marker type to fill in the plot

        > plotter.set_marker_style('Circle')

3. Build the image request

        > image_url = plotter.build_image_request('time', 'depth', 'temperature')

4. Download the image

        > plotter.download_image('temperature_section_last72hours.png')

Here's the image:

![Temperature Last 72 hours](https://github.com/kerfoot/erddapgraph/blob/main/img/temperature_section_last72hours.png)

## Profiles

The data sets served on the [IOOS National Glider Data Assembly Center](https://ioos.github.io/ioosngdac/) are stored as [TrajectoryProfile](https://www.ncei.noaa.gov/data/oceans/ncei/formats/netcdf/v2.0/index.html#templatesexamples) feature types. This feature type allows us to view individual profiles of measured or calculated geophysical parameters.  The following abbreviated example ([full example here](https://github.com/kerfoot/erddapgraph/blob/main/examples/download_profiles.py)) shows how to plot the last 24 hours of profiles from a data set.

1. Connect to the Glider DAC server

        > from erddapgraph.tabledap import TabledapPlotter
        > erddap_url = 'https://gliders.ioos.us/erddap
        > plotter = TabledapPlotter(erddap_url)

2. Set the data set ID

        > dataset_id = 'ru29-20221116T1326'
        > plotter.dataset = dataset_id

3. Set the marker type

        > plotter.set_marker_type('Circle')

4. Set the time constraint

        > plotter.add_constraint('time', '>=', 'max(time)-24hours')

5. Set the y-axis to descending

        > plotter.set_y_range(ascending=False)

6. Set the plotting variables and build the image request.  For this request, we will color code the profiles by the _time_ variable, which is the timestamp of the midpoint of each profile.

        > image_url = plotter.build_image_request('temperature', 'depth', 'time')

7. Set image destination directory

        > plotter.image_path = '/Users/kerfoot/code/erddapgraph/img'

8. Download the image

        > plotter.download_image('temperature_profiles_last24hours.png')

Here's the image:

![Last 24 Hours of Temperature Profiles](https://github.com/kerfoot/erddapgraph/blob/main/img/temperature_profiles_last24hours.png)

## Maps

The same idea applies here as in the first 2 examples, but we're going to plot the profile position longitudes and latitudes and color code them by the profile time. The full example script is available [here](https://github.com/kerfoot/erddapgraph/blob/main/examples/download_map.py).

1. Connect to the Glider DAC server

        > from erddapgraph.tabledap import TabledapPlotter
        > erddap_url = 'https://gliders.ioos.us/erddap
        > plotter = TabledapPlotter(erddap_url)

2. Set the data set ID

        > dataset_id = 'ru29-20221116T1326'
        > plotter.dataset = dataset_id

3. Set the marker type

        > plotter.set_marker_type('Circle')

4. Set the color bar

        > plotter.set_color_bar('Rainbow2')

5. Set the y-axis to ascending for increasing latitudes

        > plotter.set_y_range(ascending=True)

6. Set the plotting variables and build the image request.  For this request, we will color code the profiles positions by the _time_ variable, which is the timestamp of the midpoint of each profile.

        > image_url = plotter.build_image_request('longitude', 'latitude', 'time')

7. Set image destination directory

        > plotter.image_path = '/Users/kerfoot/code/erddapgraph/img'

8. Download the image

        > plotter.download_image('map.png')

Here's the image:

![Map](https://github.com/kerfoot/erddapgraph/blob/main/img/map.png)
