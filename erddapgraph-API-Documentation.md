> [Wiki](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-Home) ▸ **API**

Detailed documentation on the erddapgraph API

# Contents
+ [TabledapPlotter](#class-tabledapplotter)
    + [Properties](#properties)
    + [Methods](#methods)

## Class TabledapPlotter

The properties of this class are stored in the [tabledap-config.yml](https://github.com/kerfoot/erddapgraph/blob/main/config/tabledap-options.yml) file, which contains the [ERDDAP API graphic commands](https://gliders.ioos.us/erddap/tabledap/documentation.html#GraphicsCommands) and can be modified as new API configuration parameters become available. 

### Properties

#### color_bars

#### colors

#### constraints

#### constraints_query

#### continuous_options

#### *image_type*

The current response image type.  Available image types are listed in the [image_types]() property. A new response type can be specified by updating this property.

#### *image_types*

List of currently available image types.

#### *dataset_id*

The current data set id of interest. An alternate data set id can be specified by updating this property.

#### *dataset_variables*

List of variables contained in the data set identified by [dataset_id](#dataset_id).

#### datasets

#### e

#### image_app

#### image_url

#### last_request

#### legend_options

#### line_styles

#### marker_types

#### opacities

#### operators

#### plot_parameters

#### plotting_query

#### scale_options

#### server

#### servers

#### zoom_levels

### Methods

#### add_constraint

#### build_image_request

#### clear_constraints

#### remove_constraint

#### reset_plot_parameters

#### set_background_color

#### set_color_bar

#### set_legend

#### set_line_style

#### set_marker_color

#### set_marker_style

#### set_trim_pixels

#### set_x_range

#### set_y_range

#### set_zoom

#### show

#### zoom_levels 