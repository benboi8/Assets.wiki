# Globals
	sequences : list = []
	all2DVectors : list = []
	all3DVectors : list = []
	numGrids : list = []

# Func

> A container for a function reference

## \_\_init\_\_
    functionName : function reference
    args : list
    kwargs : list

## Instance Variables
	self.func = functionName
	self.args = args
	self.kwargs = kwargs
	self.finished = False
	self.delay = 0

## Methods
### self.\_\_call\_\_
 (*args, **kwargs)
> When the Func is called the function will call the function and pass in arguments and keyword arguments
> 
> Example:
> > In : 
	> example_function = Func(print, ["Hello World"])
	> example_function()
	> Out : 
	> Hello World

# Sequence

> Chains multiple functions together

## Class Variables
	Sequence.defaultTimeStep = None

## \_\_init\_\_
    args : list
    kwargs : list

## Instance Variables
	self.args = list(args)
	self.t = 0
	self.timeStep = Sequence.defaultTimeStep
	self.duration = 0
	self.funcs = []
	self.started = False
	self.paused = True
	self.loop = False
	self.autoDestroy = True
	self.loopCount = 0

## Methods
### self.\_\_str\_\_
 
> Returns a string representation of the sequence and its values

### self.Generate
 
> Generates Func's out of regular function references

### self.append
 (arg)
> Append a function reference to the Sequence 

### self.\_\_call\_\_
 
> Starts the Sequence from a function like call
### self.Start
 
> Starts the Sequence
### self.Pause
 
> Pauses the Sequence temporarily
### self.Resume
 
> Resumes a paused Sequence
### self.Stop
 
> Stops a Sequence and kills it
### self.Kill
 
> Kills the Sequence
### self.Update
 
> Updates the sequence

# Vec2

> A 2D Vector 
> Most math operations can be replaced with a list of two numbers
> Example:
> >Vec2(1, 1) + [2, 1] = Vec2(3, 2)


## Class Variables
	Vec2.origin = (0, 0)

## Class Methods
### Vec2.Random
(minX=-1, maxX=1, minY=-1, maxY=1)
> Returns a random Vec2 with x and y values within the bounds
### Vec2.GetAngle
(p1, p2, inDegrees=False)
> Returns an angle in radians (by default, can be changed by setting inDegrees to True) between two points
### Vec2.FromAngle
(angle, inDegrees=False)
> Returns a Vec2 from an angle in radians

## \_\_init\_\_
    x : float
    y : float
    lists = [] : list

## Instance Variables
	self.x = x
	self.y = y

## Methods
### self.\_\_add\_\_
 (vec)
> Returns a new Vec2 of a Vec2 + Vec2 
### self.\_\_sub\_\_
 (vec)
> Returns a new Vec2 of a Vec2 - Vec2 
### self.\_\_mul\_\_
 (vec)
> Returns a new Vec2 of a Vec2 * Vec2 
### self.\_\_floordiv\_\_
 (vec)
> Returns a new Vec2 of a Vec2 // Vec2 
### self.\_\_truediv\_\_
 (vec)
>Returns a new Vec2 of a Vec2 / Vec2 
### self.\_\_iadd\_\_
 (vec)
> Returns Vec2 += Vec2
### self.\_\_isub\_\_
 (vec)
> Returns Vec2 -= Vec2
### self.\_\_imul\_\_
 (vec)
> Returns Vec2 *= Vec2
### self.\_\_ifloordiv\_\_
 (vec)
> Returns Vec2 //= Vec2
### self.\_\_itruediv\_\_
 (vec)
> Returns Vec2 /= Vec2
### self.\_\_imod\_\_
 (vec)
> Returns Vec2 %= Vec2
### self.\_\_ipow\_\_
 (vec)
> Returns Vec2 **= Vec2
### self.\_\_pos\_\_
 
> Returns abs(Vec2)
### self.\_\_neg\_\_
 
> Returns -abs(Vec2)
### self.\_\_abs\_\_
 
> Returns abs(Vec2)
### self.\_\_floor\_\_
 
> Returns floor(Vec2)
### self.\_\_ceil\_\_
 
> Returns ceil(Vec2)
### self.\_\_trunc\_\_
 
> Returns trunc(Vec2)
### self.\_\_eq\_\_
 (vec)
> Returns Vec2 == Vec2
### self.\_\_ne\_\_
 (vec)
> Returns Vec2 != Vec2
### self.\_\_pow\_\_
 (vec)
> Returns a new Vec2 ** Vec2
### self.\_\_mod\_\_
 (vec)
> Returns a new Vec2 % Vec2
### self.\_\_dir\_\_
 
> Returns a dictionary representation
### self.\_\_str\_\_
 
> Returns a string representation
### self.\_\_round\_\_
 (n=1)
> Returns a rounded Vec2
> n is the number of digits to round too
### self.\_\_getitem\_\_
 (i)
> Allows the Vec2 to be indexed
> E.g. v1[0] + v2.x = v3.x
### self.\_\_int\_\_
 
> Returns a new vector with integer values for x and y 
### self.\_\_float\_\_
 
> Returns a new vector with float values for x and y
### self.mag
 
> Property of Vec2 returns the magnitude
### self.magSq
 
> Property of Vec2 returns the square of the magnitude
### self.dir
 
> Property of Vec2 returns the direction
### self.direction
 
> Property of Vec2 returns the direction 
### self.Set
 (x, y)
> Sets x and y of the Vec2
### self.SetX
 (x)
> Sets x of the Vec2
### self.SetY
 (y)
> Sets y of the Vec2
### self.Copy
 
> Returns a copy of the Vec2
### self.Magnitude
 
> Returns the magnitude of the Vec2
### self.MagnitudeSquared
 
> Returns the squared magnitude of the Vec2
### self.SetMagnitude
 (mag)
> Sets the magnitude for the Vec2
### self.SetMag
 (mag)
> Sets the magnitude for the Vec2
### self.Limit
 (maxValue)
> Returns a new Vec2 limited to the maxValue
### self.DirectionToPoint
 (pointOfDirection)
> Returns a Vec2 pointing to the pointOfDirection
### self.Direction
 
> Returns the direction of the Vec2
### self.Dot
 (vec)
> Returns the dot product of two Vec2s
### self.Cross
 (vec)
> Returns the dot product of two Vec2s
### self.GetEuclideanDistance
 (pos)
> Returns the Euclidean distance to a position
### self.GetTaxicabDistance
 (pos)
> Returns the Taxicab distance to a position
### self.GetEDistance
 (pos)
> Returns the Euclidean distance to a position
### self.GetTDistance
 (pos)
> Returns the Taxicab distance to a position
### self.Normalize
 
> Returns a normalized Vec2
### self.Rotate
 (angle, distanceToRotPoint=0, pointOfRot=None, inDegrees=False)
> Returns a new Vec2 Rotated by an angle in radians
### self.Heading
 (inDegrees=False)
> Returns the heading of the Vec2

# Vec3

> A 3D Vector

## Class Variables
	Vec3.origin = (0, 0, 0)

## Class Methods
### Vec3.Random
(minX=1, maxX=1, minY=-1, maxY=1, minZ=-1, maxZ=1)
> Return a random Vec3 within the bounds
### Vec3.GetAngle
(p1, p2, inDegrees=False)
> Return an angle between two Vec3s

## \_\_init\_\_
    x : float
    y : float
    z : float
    lists=[] : list

## Instance Variables
	self.x = x
	self.y = y
	self.z = z

## Methods
### self.\_\_add\_\_
 (vec)
> Returns a new Vec3 of a Vec3 + Vec3 
### self.\_\_iadd\_\_
 (vec)
> Returns  Vec3 += Vec3 
### self.\_\_sub\_\_
 (vec)
> Returns a new Vec3 of a Vec3 - Vec3 
### self.\_\_isub\_\_
 (vec)
> Returns  Vec3 -= Vec3 
### self.\_\_mul\_\_
 (vec)
> Returns a new Vec3 of a Vec3 * Vec3 
### self.\_\_imul\_\_
 (vec)
> Returns  Vec3 *= Vec3 
### self.\_\_floordiv\_\_
 (vec)
> Returns a new Vec3 of a Vec3 // Vec3 
### self.\_\_ifloordiv\_\_
 (vec)
> Returns  Vec3 //= Vec3 
### self.\_\_truediv\_\_
 (vec)
> Returns a new Vec3 of a Vec3 / Vec3 
### self.\_\_itruediv\_\_
 (vec)
> Returns  Vec3 /= Vec3 
### self.\_\_mod\_\_
 (vec)
> Returns a new Vec3 of a Vec3 % Vec3 
### self.\_\_imod\_\_
 (vec)
> Returns  Vec3 %= Vec3 
### self.\_\_pow\_\_
 (vec)
> Returns a new Vec3 of a Vec3 ** Vec3 
### self.\_\_ipow\_\_
 (vec)
> Returns a new Vec3 of a Vec3 **= Vec3 
### self.\_\_pos\_\_
 
> Returns abs(Vec3)
### self.\_\_neg\_\_
 
> Returns -abs(Vec3)
### self.\_\_abs\_\_
 
> Returns abs(Vec3)
### self.\_\_floor\_\_
 
> Returns floor(Vec3)
### self.\_\_ceil\_\_
 
> Returns ceil(Vec3)
### self.\_\_trunc\_\_
 
> Returns trunc(Vec3)
### self.\_\_eq\_\_
 (vec)
> Returns Vec3 == Vec3
### self.\_\_ne\_\_
 (vec)
> Returns Vec3 != Vec3
### self.\_\_dir\_\_
 
> Returns a dictionary representation of the Vec3 
### self.\_\_str\_\_
 
> Returns a string representation of the Vec3
### self.\_\_round\_\_
 (n=1)
> Returns a rounded Vec3
> n is the number of digits to round too
### self.\_\_getitem\_\_
 (i)
> Allows the Vec2 to be indexed
> E.g. v1[2] + v2.z = v3.z
### self.\_\_int\_\_
 
> Returns a new vector with integer values for x and y 
### self.\_\_float\_\_
 
> Returns a new vector with float values for x and y 
### self.mag
 
> Property of Vec3 returns the magnitude
### self.magSq
 
> Property of Vec3 returns the magnitude squared
### self.dir
 
> Property of Vec3 returns the direction of the vector
### self.direction
 
> Property of Vec3 returns the direction of the vector
### self.Set
 (x, y, z)
> Sets x, y, z values for the Vec3
### self.SetX
 (x)
>  Sets x for the Vec3
### self.SetY
 (y)
> Sets y for the Vec3
### self.SetZ
 (z)
> Sets z for the Vec3
### self.Copy
 
> Returns a copy of the Vec3

### self.Magnitude
 
> Returns the magnitude
### self.MagnitudeSquared
 
> Returns the magnitude squared
### self.SetMagnitude
 (mag)
> Returns a Vec3 with a magnitude of mag
### self.Limit
 (maxValue)
> Returns a Vec3 limited by maxValue 
### self.DirectionToPoint
 (pointOfDirection)
> Returns a Vec3 pointing to pointOfDirection
### self.Direction
 
> Returns the direction of the Vec3
### self.Dot
 (vec)
> Returns the dot product of two Vec3s
### self.Cross
 (vec)
> Returns the cross product of two Vec3s
### self.GetEuclideanDistance
 (pos)
> Returns the Euclidean distance to pos
### self.GetTaxicabDistance
 (pos)
> Returns the Taxicab distance to pos
### self.Normalize
 
> Returns a normalized Vec3


# Timer

> Used to time how long functions or Sequences take to run

## Methods
### self.Start
 
> Sets the start time for the timer
### self.GetDiff
 
> Returns the difference from the start time to the current time
### self.Stop
 (log=None, extraData={}, printResult=True)
> Returns the startTime, endTime and difference between them
### self.LogResults
 (log=None, extraData={})
> Writes the startTime, endTime and difference to a file
### self.Record
 (function, log=None, extraData={}, printResult=True, *args, **kwargs)
> Calls the function passed in and returns the startTime, endTime and difference 
### self.GetAverage
 (function, numOfIterations, log=None, extraData={}, printAllResults=False, printResult=True, *args, **kwargs)
> Repeats self.Record by numOfIterations and returns the startTime, endTime and average time

# def Lerp()
	(v0, v1, t)
> v0 : float
> v1 : float
> t : float between 0 and 1
 
>Linear interpolation between v0 and v1

# def AddToListOrDict()
	(lists, obj, key=None)
> lists : list
> obj : Any
> key : string = None

>Adds obj to all lists or dicts in lists
# def NowFormatted()
	(timeFormat="%d/%m/%y %H:%M:%S")
> timeFormat : string = "%d/%m/%y %H:%M:%S"

>Returns the current time in the format provided


# def Constrain()
	(v, mini, maxi)
> v : float
> mini : float
> maxi : float

> Restrict v to being between mini and maxi
> Functionally the same as max(mini, min(maxi, v))

# def Map()
	(value, start1, stop1, start2, stop2)
> value : float
> start1 : float  # lower bound of the values current range
> stop1 : float  # upper bound of the values current range
> start2 : float  # lower bound of the values target range
> stop2 : float  # lower bound of the values target range

> Re-maps a number from one range to another
> E.g. Map(0.5, 0, 1, 0, 10)
> Out: 5