> [Wiki](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-Home) ▸ **API**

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

List of currently available image types.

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

#### add_constraint()

#### build_image_request()

#### clear_constraints()

#### download_image()

#### remove_constraint()

#### reset_plot_parameters()

#### search_datasets()

#### set_background_color()

#### set_color_bar()

#### set_legend()

#### set_line_style()

#### set_marker_color()

#### set_marker_style()

#### set_trim_pixels()

#### set_x_range()

#### set_y_range()

#### set_zoom_level(zoom_level)

#### show()
 