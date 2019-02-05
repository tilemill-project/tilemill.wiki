## TileMill Roadmap

We need to lay out a Roadmap for updating TileMill and set some Milestones. This is a work in progress:

TENTATIVE

Milestone 1 - TileMill v1.0.0:
Update core mapping libraries
- Carto upgraded to v1.0.0, and all affected dependencies updated as well
- All dependencies updated to newest versions possible, without major work
- Mapnik upgraded to v3.6.2
- Update NPM to be able to install from NPM?
- Mocha tests updated to provide as much coverage as possible

Milestone 2 - TileMill v1.1.0:
Bring all forked project dependencies either in the project, or updated to use current maintained versions
- Tilelive
- Backbone
- Bones
- SphericalMercator

Milestone 3 - TileMill v1.2.0:
Add additional requested features, such as:
- Export enhanced functionality: 
  - define/display scale factor
  - bounding box with aspect ratio set
  - easily reuse prior export definition
- Import images onto final export
- Display Legend on final export
- Display Scale on final export

Milestone 4 - Packaging for easier installs on different platforms
Milestone 5 - Standalone GUI, such as Electron