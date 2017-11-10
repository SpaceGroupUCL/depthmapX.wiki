# Purpose

This is a list of things that need to be checked manually before a binary is released, ideally on the candidate binary. These should mainly be things concerning the GUI and user interactions - any issues concerning the actual analysis it results should be covered by an automated regression test.

Every time we break something in a release and a user complains about it (or we notice something is broken) that cannot be tested via the regression test framework, an entry should be created here. 

A binary should only be released if all things listed here actually work - and this should be done on all target platforms.

# Tests

## Basic functionality
- open a graph file created in an older version (e.g gallery.graph)
- save a graph file and open it again. If no graph version update, check it can be opened in the previously released version
- create a new file and import a DXF
- import a rather large DXF
- import two dxfs
- import CSV
- check that values can be displayed as table and exported as csv
- check zoom in and out works via mouse wheel, button and menu
 
## VGA
- create a grid, fill, run connectivity, link
- run all analysis types
- create an isovist
- turn grid on/off
- step depth
- make all-line map inside plan and then outside
- do the above vice-versa

## Axial / Segment
- Convert from drawing to axial
- Create and Delete a line

## Convex
- Create and Delete a polygon
