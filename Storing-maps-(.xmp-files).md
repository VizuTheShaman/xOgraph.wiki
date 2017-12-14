xOgrapher allows the user to save and load maps. When a map is saved it saved to a **.xmp** file; these are plain-text files that use a custom syntax to store map relevant data.

## Syntax
**.xmp** files start with the following two lines:
* Line0 = *Integer*,*Integer*
* Line1 = *Double*
Line 0 contains two integers separated by a comma; the first integer represents the amount of columns the map has (at depth 0), and the second integer the amount of rows. 
Line 1 contains a single double, this double represents the distance between the center of two adjacent hexes at depth 0 in meters.

The third line only contains "*==*". And is followed by lines describing the columns of the map, with each line containing exactly 1 column. These lines adhere to the following syntax:

* ColumnLine = *HexRepresentation*<sup>#rows</sup>
* *HexRepresentation* = *Character* | *Character*(*HexRepresentation*)<sup>7</sup>

A HexRepresentation represents the color/terrain of a hex and its children if the hex has children (this is the second option). The color of a token is represented by a single character.

The Lines representing the columns of the map is followed by list of *segments*.

### Segments
Segments are used to represent certain objects that are stored on the map, such as regions and points of interest. Each segment starts with an empty line containing only "--" followed by the following syntax:

 *SegmentID*;*versionNr*

This line is then followed by lines with a segment-specific plaintext representation of the element that it is concerned with. 

Note: Each element should be contained within 1 line. For example: the segment concerned with saving regions will have exactly one region represented on each line.

