![double_rotate_example_screenshot](https://github.com/malcolmsharpe/wiki/assets/348905/ba6184ce-4821-4905-82ea-0f28e2d1a3fb)

An example Double Rotate state, simulated in LifeViewer.

# Origin

Proposed by commenter "Unknown" in a [blog comment](http://dmishin.blogspot.com/2013/11/the-single-rotation-rule-remarkably.html), based on the Single Rotate rule by dmishin.

# Dynamics

Apply Margolus neighborhoods with the rule:

* If a neighborhood contains exactly one live cell, rotate it 90 degrees clockwise.
* If a neighborhood contains exactly one dead cell, rotate it 90 degrees counterclockwise.

# Simulators

* [dmishin](http://dmishin.github.io/js-revca/). Rule is included as "Double Rotate". Rule code: `0,2,8,3,1,5,6,13,4,9,10,7,12,14,11,15`.

* [LifeViewer](https://lazyslug.com/lifeviewer/). Rule code: `M0,2,8,3,1,5,6,13,4,9,10,7,12,14,11,15`. Topology must also be specified. For example, `M0,2,8,3,1,5,6,13,4,9,10,7,12,14,11,15:T256,256`.

# Properties

* Reversible, thus displays increasing entropy with time.
* No indestructible structures (unlike Single Rotate and Rotations IV, for example).
* Random initialization produces many spaceships of many different types.

## Symmetries

* Symmetric under simultaneous mirroring about gridlines and complementing (toggling liveness of cells). Thus an all-1s region displays anti-spaceships that  are mirrors of spaceships.
* Symmetric under translations by even offsets in time or space.
* Symmetric under exactly two of:
    * translation by odd offset in time
    * translation by odd offsets in both spatial axes
    * simultaneous time reversal and mirroring about gridlines
* Symmetric under 90 degree rotations about the middle points and corners of neighborhoods.

These are a little different from Critters, most notably the lack of mirror symmetry.

## Conservations

* [Conservation of genki](https://direct.mit.edu/isal/proceedings/alife2014/26/530/98985): every collision yields at least one spaceship.
* Conservation of live cell count.
* Conservation of plurality: a collision produces at least two repetends (spaceships or oscillators).

These conservations are all true of Critters, also.