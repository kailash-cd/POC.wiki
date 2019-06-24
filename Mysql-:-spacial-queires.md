Data format used : 
Well-Known Text (WKT) format.

Well-Known Text (WKT) Format
The Well-Known Text (WKT) representation of geometry values is designed for exchanging geometry data in ASCII form. The OpenGIS specification provides a Backus-Naur grammar that specifies the formal production rules for writing WKT values (see Section 11.5, “Spatial Data Types”).

Examples of WKT representations of geometry objects:

A Point:

POINT(15 20)
The point coordinates are specified with no separating comma. This differs from the syntax for the SQL Point() function, which requires a comma between the coordinates. Take care to use the syntax appropriate to the context of a given spatial operation. For example, the following statements both use ST_X() to extract the X-coordinate from a Point object. The first produces the object directly using the Point() function. The second uses a WKT representation converted to a Point with ST_GeomFromText().


mysql> SELECT ST_X(Point(15, 20));
+---------------------+
| ST_X(POINT(15, 20)) |
+---------------------+
|                  15 |
+---------------------+

mysql> SELECT ST_X(ST_GeomFromText('POINT(15 20)'));
+---------------------------------------+
| ST_X(ST_GeomFromText('POINT(15 20)')) |
+---------------------------------------+
|                                    15 |
+---------------------------------------+

--- WKT contains query --
select * from locations where contains(GEOMFROMTEXT(CONCAT('POLYGON((','-124.71679725000001 49.05952032565377,-94.48242225000001 48.94420182968879,-81.12304725000001 42.057507415959094,-66.18164100000001 47.89429937159637,-62.31445350000001 45.11235446669682,-82.70507850000001 29.716748190292584,-102.04101600000001 29.410957482021328,-119.97070350000001 34.18914955275702,-124.71679725000001 49.05952032565377','))')),GEOMFROMTEXT(CONCAT('POINT (',longitude,' ',latitude, ')')))  AND  contains(GEOMFROMTEXT(CONCAT('POLYGON((','-146.95600587500002 29.938349222904243,-81.03803712500002 29.938349222904243,-81.03803712500002 50.36128694597126,-146.95600587500002 50.36128694597126,-146.95600587500002 29.938349222904243','))')),GEOMFROMTEXT(CONCAT('POINT (',longitude,' ',latitude, ')')))  limit 0,100
