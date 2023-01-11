# Make A Graph Graphic Commands

| Graphics Command | Arguments | Description | Tabledap | Griddap | Implemented |
| ---------------- | --------- | ----------- | -------- | ------- | ----------- |
| .bgColor | =0xXXXXXXXX |Image background color | X | X | [set_background_color()]() |
| .colorBar | =palette\|continuous\|scale\|min\|max\|nSections | Color bar settings | X | X | [set_color_bar()]() |
| .color | =0xXXXXXXXX |Marker & Line color | X | X | [set_marker_color()]() |
| .draw | =string | Plot type | X | X | [set_line_style()]() |
| .font | =scaleFactor | Font scale factor | X | X | |
| .land | =string | Land mask type | X | X | |
| .legend | =string | Legend position | X | X | [set_legend()]() |
| .marker | =markerType\|markerSize | Marker type and size | X | X | [set_marker_style()]() |
| .size | =width\|height | Canvas size | X | X | | 
| .trim | =pixels | Remove image bottom whitespace except _pixels_ | X | X | [set_trim_pixels()]() |