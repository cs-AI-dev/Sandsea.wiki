# Python-Sandsea Object-Oriented Programming
Sandsea has the option to be imported as a package instead of as a system. This means that you can import Sandsea and write your own Python programs around it instead of using the built-in application.  
## Installation
To install Sandsea, go to your command line and type `py -m pip install sandsea1`. This will display some text, and then should end with telling you that Sandsea was successfully installed.  
Now, you can import Sandsea into any python program and use the entirety of the package's tools and utilities.
## Basic Usage
Sandsea has several different sub-packages that are available to you.  
The following script imports all of the subpackages, so that you don't have to type ```sandsea.``` before everything: 
```py
import sandsea
from sandsea import objects
from sandsea import examples
from sandsea import sandsea
from sandsea import sandsong
from sandsea import engine
from sandsea import ctx
```  
Alternatively, if you really want your code to be compact: 
```py
import sandsea
from sandsea.objects import *
from sandsea.examples import *
from sandsea.sandsea import *
from sandsea.sandsong import *
from sandsea.engine import *
from sandsea.ctx import *
```  
Now, we'll go over each of these sub-packages in-depth.  
## sandsea.objects
`sandsea.objects` contains most of the valuable classes that you'll need to use Sandsea. These objects mostly include *physics objects*, to say, programmatic representations of 3-dimensional objects that all work together and can represent a realistic physics system. The objects come in three different *orders*: the first-order objects are used to build the second-order objects, which are used to build the third-order objects, which can represent real 3D objects.

### objects.Point(x/v, y, z)
The Point is the most basic first-order object in Sandsea. It represents a single location in 3-dimensional space, which is defined by an X value, a Y value, and a Z value. Points can be translated, rotated around other arbitrary Points, and be otherwised transformed very easily using built-in methods. The Point class takes three arguments, each corresponding to the X, Y, and Z coordinates of the point, respectively. Alternatively, a single Vector can be provided in the first argument (see Vector above).  
#### Example Syntax
```py
1  import sandsea
2  from sandsea import objects
3  from sandsea import examples
4  from sandsea import sandsea
5  from sandsea import sandsong
6  from sandsea import engine
7
8  mypoint = objects.Point(1, 1, 1)
```
The above script will import Sandsea and its packages, then create a point named `mypoint` at coordinates (1, 1, 1) in 3-dimensional space.  
#### Methods
##### objects.Point.translate(dx, dy, dz)
Translates the point by `dx`, `dy`, and `dz` on the X, Y, and Z axes respectively. For example, consider the below script.
```py
1  import sandsea
2  from sandsea import objects
3  from sandsea import examples
4  from sandsea import sandsea
5  from sandsea import sandsong
6  from sandsea import engine
7
8  mypoint = objects.Point(1, 1, 1)
```
This script will create a point named `mypoint` at coordinates (1, 1, 1). We can also continue the script to include the `Point.translate` method of `mypoint`:
```py
7 
8  mypoint = objects.Point(1, 1, 1)
9 
10 mypoint.translate(1, 1, 1)
11
```
`mypoint.translate(1, 1, 1)` moves `mypoint` forward along the X-axis 1 unit, forward along the Y-axis 1 unit, and forward along the Z-axis 1 unit.  