To use SCARP-3D for your own profiles, you will need:

* Topographic profiles as .csv or .txt files
* Columns with headers: Point | Northing | Easting | HAE | Code
* HAE = Height Above Ellipsoid, or elevation
* Code = point type; P = profile; S = scarp; M = midpoint
* If you want to include uncertainty estimates for Easting and Northing, you will also need the columns: E.error | N.error
* The order of columns 1-4 (or 1-6 with errors) doesn't matter as long as the headers are correct


***

* If you are using point selections by multiple people, each selection should be in its own column with a unique header
* Codes for individual profile selections (columns 6:n or 8:n) are: U = uphill point; L = downhill point; M = midpoint