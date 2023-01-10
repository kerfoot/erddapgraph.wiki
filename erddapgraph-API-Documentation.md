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

#### color_bars

List of available color bars.

#### colors

List of available colors for background color and marker color.

#### constraints

Dictionary of constraints added via the [add_constraint()](#add_constraint) method.

#### constraints_query

#### continuous_options

List of strings specifying whether the color bar is continuous or broken into discrete levels.

#### *image_type*

The current response image type.  Available image types are listed in the [image_types]() property. A new response type can be specified by updating this property.

#### image_types

List of currently available image types.

#### *dataset_id*

The current data set id of interest. An alternate data set id can be specified by updating this property.

#### dataset_variables

List of variables contained in the data set identified by [dataset_id](#dataset_id).

#### datasets

Pandas data frame containing all of the data sets currently hosted on the specified ERDDAP server.

#### e

Valid [erddapy.ERDDAP](https://ioos.github.io/erddapy/erddapy.html) server connection object. 

#### *image_app*

Name of the system command to open downloaded images.

#### image_url

The most recently constructed image URL resulting from calling [build_image_request()](#build_image_request)

#### last_request

The most recently sent [image_url](#image_url)

#### legend_options

List of available legend position.

#### line_styles

List of available line styles.

#### marker_types

List of available marker types.

#### opacities

List of hexadecimal values representing the opacity channel of the [background_color]().

#### operators

List of available constraint operators.

#### plot_parameters

Dictionary of current [ERDDAP Make A Graph graphics commands](https://gliders.ioos.us/erddap/tabledap/documentation.html#GraphicsCommands) as set by [instance methods](#methods).

#### plotting_query

#### scale_options

#### *server*

Current ERDDAP server URL. A connection to a different server can be created by updating the value of this property with a valid ERDDAP server URL or an [erddapy.server](https://ioos.github.io/erddapy/erddapy.html) server shortcut name.

#### servers

List of [erddapy.server](https://ioos.github.io/erddapy/erddapy.html) server shortcuts.

#### zoom_levels

List of available zoom levels.

### Methods

#### add_constraint(variable, operator, value)

#### build_image_request(x, y[, c])

#### clear_constraints()

#### download_image(path, clobber=bool, show=bool)

#### remove_constraint(variable_operation)

#### reset_plot_parameters()

#### search_datasets(target_string)

#### set_background_color(color)

#### set_color_bar(color_bar_name)

#### set_legend(location)

#### set_line_style(line_style)

#### set_marker_color(color)

#### set_marker_style(marker)

#### set_trim_pixels(pixels)

#### set_x_range(min_value=float, max_value=float, ascending=bool, scale=type)

#### set_y_range(min_value=float, max_value=float, ascending=bool, scale=type)

#### set_zoom(zoom_level)

#### show()
 