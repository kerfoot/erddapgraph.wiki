# Make A Graph Graphic Commands

The following table lists the [available ERDDAP Make A Graph Commands]() and the [TabledapPlotter](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation) methods (if implemented).

| Graphics Command | Arguments | Description | Implemented |
| ---------------- | --------- | ----------- | ----------- |
| .bgColor | =0xXXXXXXXX |Image background color | [set_background_color()](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#set_background_color) |
| .colorBar | =palette\|continuous\|scale\|min\|max\|nSections | Color bar settings | [set_color_bar()](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#set_color_bar) |
| .color | =0xXXXXXXXX |Marker & Line color | [set_marker_color()](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#set_marker_color) |
| .draw | =string | Plot type  | [set_line_style()](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#set_line_style) |
| .font | =scaleFactor | Font scale factor  | |
| .land | =string | Land mask type  | |
| .legend | =string | Legend position  | [set_legend()](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#set_legend) |
| .marker | =markerType\|markerSize | Marker type and size  | [set_marker_style()](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#set_marker_style) |
| .size | =width\|height | Canvas size  | | 
| .trim | =pixels | Remove image bottom whitespace except _pixels_  | [set_trim_pixels()](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#set_trim_pixels) |
| .vec | =value | Vector scale factor  | |
| .xRange | =min\|max\|ascending\|scale | x axis settings | [set_x_range()](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#set_x_range) |
| .yRange | =min\|max\|ascending\|scale | y axis settings  | [set_y_range()](https://github.com/kerfoot/erddapgraph/wiki/erddapgraph-API-Documentation#set_y_range) |