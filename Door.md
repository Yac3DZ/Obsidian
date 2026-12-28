# Open items

Everything still open, sorted on 2026-12-24. The sessions below hold only what is done.
The release steps (tests, licences, package, shop page) are in docs/RELEASE.md.

## For 1.0
- [x] Wood **tint** (D184)
- [x] fix wood material scale and resolution ==Yacine: which wood, and what looks wrong?==
- [x] add door handle animations (D193, D194)
- [x] fix bar door handle system ==Yacine: what is wrong with it?==
- [x] add some good texture materials to the door handles and hinges and latches
- [x] add more material option to the door handle (D202, D204)
- [x] Unify knobs models, remove extra ones (six knobs, D180)
- [ ] mark everything as asset
- [x] Design icons for assets and addon
- [x] Top Rail shouldn't always follow the top frame shape, make it an option 
- [x] I think the latches should automatically show when having a door handle
- [x] add missing screws in latches
- [x] we need to add double door option
- [x] I found a bug, latches and hinges boolean doesn't work when choosing framless door
- [x] I chose flower grip, and gave it one level of subdi, and the door became very laggy and slow, it also took a while when changing for 0 to 1 subdi, and the bake takes some time as well, is there a way we can optimize this, or is  this just limitation
- [x] add bathroom lock 2x
- [ ] create a hover effect where you can select parts like Still, Rails, Panels, and a popup nenu shows the exact  panel with it's settings to adjust instead of looking for it inside that long panel list
- [x] add more glasing dividers designs (8 more, D198)
- [x] can we do angled groove 0deg 90deg 45deg (D195)
- [x] shift panel shifting
- [x] add option to switch shutter direction (D198)
- [x] metal brush direction (D198)
- [x] (looks fine now, Yacine 2026-12-26) fix glass scalling material in Eevee, and fix Eevee in general, maybe create a double input, one for Cycles and one for Eevee.
- [x] (D199) the door handle panel is getting too long and hard to read, can we pack the parts better into neet boxes to make it easy to ready like panels but preferably no panels unless it's the best option
- [x] organize the geo node to make it more readable
- [x] add designs on knobs too like the plates
- [x] add glass/ dimande like material and glosy marble white black glossy mat (D202; plain glossy white and black instead of marble)
- [x] (D201) the play is too thine can we make it 33% thicker maybe
- [x] should the door width scale from the center or stay as is
- [ ] should we make it so that the user is forced to bake before he can animate, and visversa, he can't change the dimentions or other stuf that are baked until he unbakes
- [ ] add a new shape type for the rails dividers  or it could bit part of round, check image below 
![[Screenshot-2026-12-26-165502.png|377]]
![[Screenshot-2026-12-26-165605.png|605]]
![[Screenshot-2026-12-26-165658.png|404]]


## Fix bugs
- [x] fix latch material screw material and Key cylinder material when having materials that detects edges (should be separate them) 
![[Screenshot-2026-12-26-145850.png|517]]

- [x] the  groove shouldn't change the panel or grain direction  from these reference images, is that more accurate? ![[Pasted image 20261226150328.png]]![[Pasted image 20261226150154.png]]
![[Screenshot-2026-12-26-165833.png|140]]

- [x] Materials sometimes don't show up when I Assign them it defaults to a white stardard material I guess, I have to added to the obj itself (in material property for some reason, otherwise the mat) 
- [x] I think bake door and Animation should be next to each other what do you think



 `just a fun idea unrelated : create a gloabe app or addon, to create realistic gload texture`  `Origami Animation add-on`

## Later, in updates
- [ ] add Inner panels placks vertical and horizontal and diagonal, and also Barn style
- [ ] add metal mesh opotion with glass inside panel
- [ ] do mirror panel
- [ ] do the oval inner shape panel, it could be a mirror
- [ ] do the pointy panel
- [ ] add shear option to mid rails
- [ ] More woods: add at least 5-10 wood material options (now 4 woods and Painted)
- [ ] More handles: 10 from each category: Knob, Bar, handle (now 12 levers, 6 knobs, 6 bars)
- [ ] Door handle builder: make a handle separately, then pick it for a door
- [ ] Generate a door from a photo or a description (version 2)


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

- [x] Add **Bake** option to speed animation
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
- [x] Add auto bake or manual bake  to the addon (D68: Bake / Free Bake in the add-on, the door opens after the bake)
- [x] fix performance if possible (a rebuild is 60 to 90 ms, curved tops included, measured 2026-12-16; bake for animation, D68)


### Door Handle
- build a dynamic door handle system, it consists of 2 main parts:
      1. Outside: Consist of Door handle
      2. Inside: Consists of Latch

- [x] Add Hinges types (Butt Square, Butt Round, Concealed, D160)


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
- [x] plane how to cut out holes for the hinges and the latch plats on the frame (D160, D165)
- [x] add the fram group input to the main group node (AD Panel Door's Frame panel, D62)
- [x] integrat the now door frame geo node to the main door geo node (D62)
- [x] add gap option between the door and frame (Main Gap all round, D39)

### Hinges
- [x] Plan Hinges structure (D160)
- [x] Add Hinges types (D160)
- [x] plane how to cut out holes for the hinges and the latch plats on the frame: ==Use Boolean== (D160, D165)

### Material
- [x] Add material grain (grain direction on every part, D54)
- [x] add at least 10 Glass material/ textures/ design options (11 glass types and 4 leaded designs, D170 to D177)

### Session Part 1
- [x] limit round corner radius to the width of the door
- [x] fix snaping issue
- [x] use math instead of inset for door frame shape
- [x] add 3 frame types


### Session 2
- [x] Build a robust curve to profile node group to use for every case
- [x] add uv to the frame if it's not heavy (D54)
- [x] add grain direction for frame (D54)
- [x] replace the old frame with our new frame and add all the necessary group inputs 
- [x] generat obj cuts with or new outlines for top door shape (the add-on's wall cutter follows all 4 top shapes, D79)
- [x] Plan menus that opens up or closes Advanced/ Custom options so the panels can stay clean (Advanced Options toggles, rules in door_inputs.json)


### Session 3
- [x] Add Grain direction
- [x] Add Grain direction to specific part of the Profile (give some edges a specific attribute)
- [x] Add option to make the bottom edge of the rail follow th top edge 
- [x] Add my personal Profile design and repolace the AI generated ones
- [x] the segemet should  be divided by the two round corners, if 32 it should be 16 - 16
- [x] grain to frame
- [x] remove seam type Gap
- [x] groove should not add segments to the profiles, profiles should happen before the groove
- [x] add Shutter as a third fill option for inside panel (D86)
- [x] add option to change door opening direction (left right front back)
- [x] add new frame profiles
- [x] by default make the curve maintain it's shape, then give an two options (D94, D95: always keeps its proportions; Top Width, Point)
- [x] add glass dividers
- [x] Add more presets Layout (17 layouts, D82)
- [x] the curve profile should not chane shape when scaling (D94)
- [x] Render / Design the thumbnails (library thumbnails: raking light, sharp shadows, D85)
- [x] make assets for frame profile (D92)
- [x] How does the door gap correspond to hinges and hinge type (the hinges follow the gap, 5 mm at most, D161 to D163)
- [x] glass fill extends through the whole profile , but it should only start where the profile ends instead
- [x] fix door rotation

## Session 4
- [x] plan door handle system (plates built in nodes, modelled grips, D122)
- [x] model door handle parts
- [x] Fix Shutter behavior
- [x] **Plate profiles:** 5–10, drawn like the panel profiles.
- [x] add frameless door option
- [x] refit door option is not working (D156)
- [x] add 3 rectangle door handle
- [x] double check the key cylinder size
- [x] **Custom outlines:** the ornate shapes.
- [x]  **Grips:** the kit cleaned up to the convention: origin at the spindle on the face, +Y outward, 
- [x] levers pointing −X, scale applied. One object per grip.
  
  
## Session 5
- [x] Add hinges, two or three types (hidden, simple)
- [x] the screws are too close to each other, move the top part by 2mm and the bottom  by -2mm 
- [x] Add hole for the hinges, and wood side cut 
- [x] add wood material options and material menu (D141, D143; the **tint** is in the 1.0 list)
- [x] separate the profile material from the inside panel material (D166, D167)
- [x] fix the  door rotation direction
      

## Session 6
- [x] add glass panel designs and proper material (D170 to D177)
