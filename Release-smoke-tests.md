# Purpose

This is a list of things that need to be checked manually before a binary is released, ideally on the candidate binary. These should mainly be things concerning the GUI and user interactions - any issues concerning the actual analysis it results should be covered by an automated regression test.

Every time we break something in a release and a user complains about it (or we notice something is broken) that cannot be tested via the regression test framework, an entry should be created here. 

A binary should only be released if all things listed here actually work - and this should be done on all target platforms.

# Tests

## Basic functionality
- open a graph file created in an older version (e.g gallery.graph)
- save a graph file and open it again. If no graph version update, check it can be opened in the previously released version
- create a new file and import a DXF (testdata/barnsbury_extended1.dxf)
- import a rather large DXF (testdata/barnsbury_extended2.dxf)
- import MIF/MID files (testdata/barnsbury_segment_lines.mif)
- import NTF file (testdata/simple_axial_lines.ntf)
- import line CSV (testdata/gallery_connected_merge_links.txt)
- import point CSV (testdata/gallery_graph_vga.txt)
- import RT1 (testdata/barnsbury_axial.RT1)
- import two dxfs
- check that values can be displayed as table and exported as csv
- check zoom in and out works via mouse wheel, button and menu
- create new axial map
- create new segment map
- create new convex map
 
## VGA
- create a grid, fill, run connectivity, link
- run all analysis types
  - isovist
  - local visibility
  - global visibility
  - metric
  - angular
  - through-vision
- step depth
  - metric
  - visual
  - angular
- create an isovist
- turn grid on/off
- make all-line map inside plan and then outside
- do the above vice-versa

## Axial / Segment
- Convert from drawing to axial
- Convert from drawing to segment
- Convert from drawing to convex
- Convert from axial to segment
- Create and Delete a line

## Convex
- Create and Delete a polygon
