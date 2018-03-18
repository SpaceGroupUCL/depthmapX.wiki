This should be a list of all relevant changes to depthmapX, and which release they have gone into. Anything below a release header is included in that release, anything above the latest release is not released yet.

## Next release
**GUI**
- Re-enabled warnings coming from various heavy operations ([PR #152](https://github.com/SpaceGroupUCL/depthmapX/pull/152))
- Made sure the "Add column" button is disabled if there's no visible map ([PR #151](https://github.com/SpaceGroupUCL/depthmapX/pull/151))
- Fixed a bug where depthmapX would crash if two consecutive all-line maps were made into one drawing ([Issue #94](https://github.com/SpaceGroupUCL/depthmapX/issues/94))
- Fixed opening .graph files in mac-os by double clicking and provided a .graph file icon ([PR #128](https://github.com/SpaceGroupUCL/depthmapX/pull/128))
- Fixed the drawing layer tree when more htan one dxf is imported ([PR #125](https://github.com/SpaceGroupUCL/depthmapX/pull/125))
- Made sure the main window toolbar and statusbar are also updated through the GLView ([PR #126](https://github.com/SpaceGroupUCL/depthmapX/pull/126), [PR #123](https://github.com/SpaceGroupUCL/depthmapX/pull/123))
- Fix an issue where only one isovist would be made although many points were selected ([PR #117](https://github.com/SpaceGroupUCL/depthmapX/pull/117)
- Made the 3D View work again ([PR #122](https://github.com/SpaceGroupUCL/depthmapX/pull/122))
- Allowed multiple selection in the GLView by pressing shift ([PR #114](https://github.com/SpaceGroupUCL/depthmapX/pull/114))

**General**
- Allowed parsing ellipses and fixed arcs in DXFs ([PR #119](https://github.com/SpaceGroupUCL/depthmapX/pull/119), [PR #120](https://github.com/SpaceGroupUCL/depthmapX/pull/120))
- Fixed MapInfo importing ([PR #111](https://github.com/SpaceGroupUCL/depthmapX/pull/111))

**CLI**
- Allowed the CLI to show the version of the application ([PR #127](https://github.com/SpaceGroupUCL/depthmapX/pull/127))
- Allowed the CLI to calculate step-depth in pointmaps ([PR #129](https://github.com/SpaceGroupUCL/depthmapX/pull/129))
- Allowed importing DXFs from the CLI ([PR #105](https://github.com/SpaceGroupUCL/depthmapX/pull/105))

**Internal**
- Replaced many custom containers to STL containers ([PR #138](https://github.com/SpaceGroupUCL/depthmapX/pull/138), [PR #139](https://github.com/SpaceGroupUCL/depthmapX/pull/139), [PR #142](https://github.com/SpaceGroupUCL/depthmapX/pull/142), [PR #144](https://github.com/SpaceGroupUCL/depthmapX/pull/144), [PR #134](https://github.com/SpaceGroupUCL/depthmapX/pull/134), [PR #135](https://github.com/SpaceGroupUCL/depthmapX/pull/135), [PR #109](https://github.com/SpaceGroupUCL/depthmapX/pull/109))
- Provided an axial map and an all-line map without continuous Refs for testing the STL maps  ([PR #143](https://github.com/SpaceGroupUCL/depthmapX/pull/143), [PR #146](https://github.com/SpaceGroupUCL/depthmapX/pull/146), [PR #148](https://github.com/SpaceGroupUCL/depthmapX/pull/149))
- Replaced locking via bool flags with mutexes ([PR #115](https://github.com/SpaceGroupUCL/depthmapX/pull/115))
- General cleanup ([PR 133](https://github.com/SpaceGroupUCL/depthmapX/pull/133))
- Split the parsing of old MetaGraphs into a separate standalone library ([PR #106](https://github.com/SpaceGroupUCL/depthmapX/pull/106))

## Release 0.60
- Changed the main map window to one using OpenGL
- Removed idepthmap, idepthmapx and gmlmap
- Allowed dxf to parse blocks of in deep hierarchies (block within a block, blockception)
- Removed paftl from dxf, p2dpoly and pafmath
- Created tests for dxf parsing
- Forced agent analysis with occlusion look to prompt for isovist analysis first
- Made the EPS export scale optional
- Provided a new preferences dialog
- Allowed opening empty graphs
- Allowed selecting the "Ref" attribute
- Various object deletion fixes
- Fixed Save As..
- Created an axial, isovist, agents and export options for the cli
- Allowed exporting pointmap, axial and segment connections
- Removed pstring and plist
- Fixed table view scrolling for mac
- Fixed depthmapView for mac
- Provided the automatic building and uploading scripts (client and server)
- Provided regression tests for isovists and axial lines analysis

## Release 0.55 beta
- Fixed some internal memory/runtime issues
- Import links from file
- Fixed crash on zoom-out issue
- command line app (depthmapXcli)
- restructured the code base to have more libraries that can be tested and reused
- added catch as unit test framework
- made simple mode option persistent
- fixed persistence of user options on Windows
- fixed mouse wheel zoom (center on mouse pointer, not center of the map)