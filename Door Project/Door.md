#### Dynamic inside panels system
- create a dynamic inside panel system so you can use it to create multiple presets from it.
- it will contain two types horizontal or vertical, to make it less complicated.
- for the complicated ones we have to use separate geo nodes.


# todo
- [x] create the logic for the simple grid system
- [x] add option to switch between horizontal and vertical
- [x] Add option for mid Curve / Arch
- [x] Add option for bottom Curve / Arch
- [x] implement some presets.
- [x] Find a way to make the space between vertices is dependent on sin wave
- [x] add advanced option for arch/curve controls, like making it for each column or combined.
- [x] fix the mid mulls gap issue when having one column
- [x] fix wood material in the inside.
- [x] find a way to rotate the door without breaking the material texture object coordinates.
- [x] Improve UI for top bottom mid arch/ curve
- [x] Add more options for round panel type
- [x] Fix round panel radius option, when having left and right options to full radius.
- [x]  add option for round top and arched top door and frame using boolean

- [x] make a node setup that unifies the profile dimensions - using Bounding box
- [x] fix shading of the profile
- [x] find a way to set grain direction for the profile

- [x] Add  **Offset Mid Rail** option
- [x] Add **Offset Mid Mull** option

- [x]Add **Bake** option to speed animation
- [x] Fix Groove Bug on the edges (depends on width)


### Door Addon
- [x] Implement Twinmotion like drage and drop door to fit exactly where the opening is
- [x] Drage drop onto a wall adds boolean and cuts out where the door should be
- [x] when deleteing a door, its boolean cutout should be deleted as well
- [x] use Float Boolean Solver, and extend the bottom cutout to avoid z fighting error in boolean
User Recomendation: ==Make sure the wall is clear from edges to make the boolean work correctly==
- [x] Add option to flip the door when placing it
- [x] Remove unnessecary options
- [x] implement the fourth option "round top"
- [x] can we fix snaping issues when boolean is using the cutout door collection
- [ ] Add auto bake or manual bake  to the addon
- [ ] fix performance if possible


### Door Handle
- build a dynamic door handle system, it consists of 2 main parts:
      1. Outside: Consist of Door handle
      2. Inside: Consists of Latch

- [ ] Add three categoeries of door handle 10 from each category: Knob, Bar, handle
- [ ] Add Hinges types


### Frame
- [x] Plan frame structure  : It will consist of base frame and two covers from the inside and outside
- [x] Add frame Shape:  **Arch, Round Corner, Rectangle ** and **Round**
- [x] add round frame (not just arch frame)
- [x] Add a functional Base Frame
- [x] Add outer frame cover with profile design options
- [x] Add frame Design:
      1. Profile Frame
      2. Classic 1 on 2
      3. Simple 1 between 2
- [x] Add Frame Topes:
![[Screenshot-2026-11-28-010742.png|425]]
- [ ] plane how to cut out holes for the hinges and the latch plats on the frame
- [ ] add the fram group input to the main group node
- [ ] integrat the now door frame geo node to the main door geo node
- [ ] add gap option between the door and frame 

### Hinges
- [ ] Plan Hinges structure
- [ ] Add Hinges types
- [ ] plane how to cut out holes for the hinges and the latch plats on the frame: ==Use Boolean==

### Material
- [ ] Add material grain
- [ ] add at least 5-10 wood material options
- [ ] add at least 10 Glass material/ textures/ design options

### Session Part 1
- [x] limit round corner radius to the width of the door
- [x] fix snaping issue
- [x] use math instead of inset for door frame shape
- [x] add 3 frame types


### Session 2
- [x] Build a robust curve to profile node group to use for every case
- [ ] add uv to the frame if it's not heavy
- [ ] add grain direction for frame 
- [x] replace the old frame with our new frame and add all the necessary group inputs 
- [ ] generat obj cuts with or new outlines for top door shape
- [ ] Plan menus that opens up or closes Advanced/ Custom options so the panels can stay clean


### Session 3
- [x] Add Grain direction
- [x] Add Grain direction to specific part of the Profile (give some edges a specific attribute)
- [ ] Add option to make the bottom edge of the rail follow th top edge 
- [x] Add my personal Profile design and repolace the AI generated ones
- [x] the segemet should  be divided by the two round corners, if 32 it should be 16 - 16
- [x] grain to frame
- [x] remove seam type Gap
- [x] groove should not add segments to the profiles, profiles should happen before the groove
- [x] add Shutter as a third fill option for inside panel
- [ ] add metal mesh opotion with glass inside panel
- [ ] add Inner panels placks vertical and horizontal and diagonal, and also Barn style
- [x] add option to change door opening direction (left right front back)
- [ ] add new frame profiles
- [ ] by default make the curve maintain it's shape, then give an two options 
- [ ] add glass dividers
- [ ] Add more presets Layout
- [ ] Design icons for assets and addon
- [ ] the curve profile should not chane shape when scaling
- [ ] Render / Design the thumbnails 
- [ ] make assets for frame profile
- [ ] How does the door gap correspond to hings and hing type