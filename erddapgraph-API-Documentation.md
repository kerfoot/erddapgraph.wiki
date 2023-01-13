> [Wiki](https://github.com/kerfoot/erddapgraph/wiki) ▸ **API**

Detailed documentation on the erddapgraph API

# Contents
+ [TabledapPlotter](#class-tabledapplotter)
    + [Properties](#properties)
    + [Methods](#methods)

## Class TabledapPlotter

The properties of this class are stored in the [tabledap-config.yml](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml) file, which contains the [ERDDAP API graphic commands](https://gliders.ioos.us/erddap/tabledap/documentation.html#GraphicsCommands) and can be modified as new API configuration parameters become available. 

### Properties

The following a list of instance properties.  Properties containing [graphics command options](https://gliders.ioos.us/erddap/tabledap/documentation.html#GraphicsCommands) are built from the [tabledap-config.yml](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml) configuration file.  Italicized properties are assignable and can be used to change the value of property.

#### background_color

Graphics command specifying the current image background color. The background color is specified as an 8 digit hexadecimal value in the form 0xAARRGGBB, where AA, RR, GG, and BB are the opacity, red, green and blue components, respectively. For the opacity, 00 is transparent and FF is fully opaque. The background color is changed via the [set_background_color()](#set_background_color) method.

#### color_bars

List of available color bars. Loaded from the [class configuration file](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml).

#### color_bar

Graphics command specifying the current color bar settings. The color bar graphics command is changed via the [set_color_bar()](#set_color_bar) method.

#### colors

List of available colors for background color and marker color. Loaded from the [class configuration file](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml).

#### constraints

Dictionary of constraints added via the [add_constraint()](#add_constraint) method.

#### constraints_query

Formatted query based on the currently set constraints.

#### continuous_options

List of strings specifying whether the color bar is continuous or broken into discrete levels. Loaded from the [class configuration file](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml).

#### *dataset_id*

The current data set id of interest. An alternate data set id can be specified by updating this property.

#### dataset_variables

List of variables contained in the data set identified by [dataset_id](#dataset_id).

#### datasets

Pandas data frame containing all of the data sets (datasetID=allDatasets) currently hosted on the specified ERDDAP server.

#### e

Valid [erddapy.ERDDAP](https://ioos.github.io/erddapy/erddapy.html) server connection object. 

#### *image_type*

The current response image type.  Available image types are listed in the [image_types]() property. A new response type can be specified by updating this property.

#### image_types

List of currently available image types. [Supported image types](https://gliders.ioos.us/erddap/tabledap/documentation.html#imageFileTypes)

#### *image_app*

Name of the system command to open downloaded images.

#### *image_path*

Destination directory for downloaded images.

#### image_url

The most recently constructed image URL resulting from calling [build_image_request()](#build_image_request)

#### last_request

The most recently sent [image_url](#image_url)

#### legend_options

List of available legend position. Loaded from the [class configuration file](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml).

#### legend

Graphics command specifying the legend position setting.  The legend bar graphics command is changed via the [set_legend()](#set_legend) method.

#### line_style

Graphics command specifying the current line style. The line style graphics command is changed via the [set_line_style()](#set_line_style) method.

#### line_styles

List of available line styles. Loaded from the [class configuration file](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml).

#### marker

Graphics command specifying the marker style and size. The marker graphics command is changed via the [set_marker_style()](#set_marker_style method).  The graphics command for the marker color is changed via the [set_marker_color()](#set_marker_color) method.

#### marker_types

List of available marker types. Loaded from the [class configuration file](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml).

#### marker_color

Graphics command specifying the marker color.  The marker color graphics command is changed via the [set_marker_color()](#set_marker_color) method.  The graphics command for the marker type and size is changed via the [set_marker_style()](#set_marker_style) method.

#### opacities

List of hexadecimal values representing the opacity channel of the [background_color](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#background_color). Loaded from the [class configuration file](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml).

#### operators

List of available constraint operators. Loaded from the [class configuration file](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml).

#### plot_parameters

Dictionary of current [ERDDAP Make A Graph graphics commands](https://gliders.ioos.us/erddap/tabledap/documentation.html#GraphicsCommands) as set by [instance methods](#methods).

#### plotting_query

#### scale_options

List of available scale types. Loaded from the [class configuration file](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml).

#### *server*

Current ERDDAP server URL. A connection to a different server can be created by updating the value of this property with a valid ERDDAP server URL or an [erddapy.server](https://ioos.github.io/erddapy/erddapy.html) server shortcut name.

#### servers

List of [erddapy.server](https://ioos.github.io/erddapy/erddapy.html) server shortcuts.

#### x_range

Graphics command specifying the x-axis minimum value, maximum value, direction and scale.  This graphics command can be changed using the [set_x_range()](#set_x_range) method.

#### y_range

Graphics command specifying the y-axis minimum value, maximum value, direction and scale.  This graphics command can be changed using the [set_y_range()](#set_y_range) method.

#### zoom

Graphics command specifying the current zoom level, where applicable.  Zoom levels are only used for map images.  The graphics command for zoom level can be changed using the [set_zoom_level()](#set_zoom_level) method.

#### zoom_levels

List of available zoom levels. Loaded from the [class configuration file](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml).

### Methods

The following methods are used to configure the plotting parameters and constraints, build the image url and download the image to the local filesystem.

#### add_constraint()

> .add_constraint(variable, operator, value)

[Set an optional constraint](https://github.com/kerfoot/erddapgraph/wiki/Cookbook#constraints) to filter the data prior to creating the image.  Available operators are found in the [operators](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#operators) property.  

#### build_image_request()

> .build_image_request(x, y[, c])

Specify the x, y and optionally c variables to create a valid ERDDAP image request.  If specified, the c variable is use to color code the x and y points.

#### clear_constraints()

> clear_constraints()

Clear all current data filtering constraints.

#### download_image()

> download_image(image_name, clobber=False, show=False)

Send the current image request url (built from [build_image_request()](#build_image_request) and write the image to [image_path()](#image_path) using the specified image name.  Existing images are preserved unless clobber is set to True).

#### remove_constraint()

#### reset_plot_parameters()

Clear all modified [plot_parameters](#plot_parameters) and restore the defaults.

#### search_datasets()

> search_datasets(target_string)

Search all data sets on the current [ERDDAP server](#e) for the target string, which is a string or regular expression specifying the string to search for in data set ids contained in [datasets](#datasets).

Returns the list of matched data set ids.

#### set_background_color()

> set_background_color(color, opacity=hex_opacity))

Set the image canvas background color and opacity.  Available colors are found in [colors](#colors).  This name is converted to it's hexadecimal value and appended to the opacity setting to form a value of the form: '0xXXRRGGBB', where __XX__ is the opacity and __RRGGBB__ is the color represented by the red, green and blue channels, respectively.

#### set_color_bar()

> set_color_bar(color_bar)

Set the color bar name form a name in [color_bars](#color_bars).

#### set_legend()

> set_legend(position)

Set the legend position or remove it from the image.  Available values are found in [legend_options](#legend_options).

#### set_line_style()

> set_line_style(style)

Set the plot type to __style__.  Available styles are found in [line_styles](#line_styles).

#### set_marker_color()

> set_marker_color(color)

Set the marker color.  Available values are found in [colors](#colors) and this value is converted to it's hexadecimal value representing the red, green and blue channels, respectively.

#### set_marker_style()

> set_marker_style(marker, size=5)

Set the [marker type](#marker_types) and size.

#### set_trim_pixels()

> set_trim_pixels(num_pixels)

Set the number of pixels to keep when removing whitespace from the bottom of the plot.

#### set_x_range()

> set_x_range(minimum, maximum, ascending=False, scale='Linear')

Set the minimum and maximum values and, optionally, the direction and scale type of the image x-axis.

#### set_y_range()

> set_y_range(minimum, maximum, ascending=False, scale='Linear')

Set the minimum and maximum values and, optionally, the direction and [scale type](#scale_options) of the image y-axis.

#### set_zoom_level(zoom_level)

> set_zoom_level(zoom_level)

For map plots, set the zoom level for the created image.


#### show()

> show()

Convenience method to display the most recently downloaded image.  This method requires that [image_app](#image_app) is set to the path of the underlying system image viewer, if available.

 