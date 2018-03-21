For tomorrow’s meeting, I have prepared an initial rough draft of specs for the slit mask design tool, based on a conversation I had with Brad Holden 2 years ago.

Inputs:

positions on sky
object type (target, alignment star, guide star)
object priority
epoch of coordinates
slit dimensions
mask center and PA
Outputs:

mask design in format appropriate for the milling machine and for the slit mask database at Lick
ds9 region file
list of accepted/rejected objects
Process:
read input coordinates and precess them to common epoch
load a sky survey image or a user image
overlay field of view on the image and display list of targets
manual add a slit on a target (centering or absolute positioning)
automatically add slits maximizing priority
modify/erase slit
specify slit PA
erase all slits and stars over
move mask center, change PA
Keep open the possibility of interacting in real time with a database (load your mask design, edit them… , retrieve)