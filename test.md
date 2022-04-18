
# Wait

> CLASS_DESCRIPTION_HERE

### \_\_init\_\_
    duration : REPLACE_WITH_TYPE

### Instance Variables
	self.duration = duration

# Func

> CLASS_DESCRIPTION_HERE

### \_\_init\_\_
    functionName : REPLACE_WITH_TYPE
    args : REPLACE_WITH_TYPE
    kwargs : REPLACE_WITH_TYPE

### Instance Variables
	self.func = functionName
	self.args = args
	self.kwargs = kwargs
	self.finished = False
	self.delay = 0

### Methods
##### self.\_\_call\_\_
 	(*args, **kwargs)
> METHOD_DESCRIPTION_HERE

# Sequence

> CLASS_DESCRIPTION_HERE

### Class Variables
	Sequence.defaultTimeStep = None

### \_\_init\_\_
    args : REPLACE_WITH_TYPE
    kwargs : REPLACE_WITH_TYPE

### Instance Variables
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

### Methods
##### self.\_\_str\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.Generate
 	()
> METHOD_DESCRIPTION_HERE
##### self.append
 	(arg)
> METHOD_DESCRIPTION_HERE
##### self.\_\_call\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.Start
 	()
> METHOD_DESCRIPTION_HERE
##### self.Pause
 	()
> METHOD_DESCRIPTION_HERE
##### self.Resume
 	()
> METHOD_DESCRIPTION_HERE
##### self.Stop
 	()
> METHOD_DESCRIPTION_HERE
##### self.Kill
 	()
> METHOD_DESCRIPTION_HERE
##### self.Update
 	()
> METHOD_DESCRIPTION_HERE

# Vec2

> CLASS_DESCRIPTION_HERE

### Class Variables
	Vec2.origin = (0, 0)

### Class Methods
	Vec2.Random(minX=-1, maxX=1, minY=-1, maxY=1)
	Vec2.GetAngle(p1, p2, inDegrees=False)
	Vec2.FromAngle(angle, inDegrees=False)

### \_\_init\_\_
    x : REPLACE_WITH_TYPE
    y : REPLACE_WITH_TYPE
    lists=[] : REPLACE_WITH_TYPE

### Instance Variables
	self.x = x
	self.y = y

### Methods
##### self.\_\_add\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_sub\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_mul\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_floordiv\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_truediv\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_iadd\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_isub\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_imul\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_ifloordiv\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_itruediv\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_imod\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_ipow\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_pos\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_neg\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_abs\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_floor\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_ceil\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_trunc\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_eq\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_ne\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_pow\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_mod\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_dir\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_str\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_round\_\_
 	(n=1)
> METHOD_DESCRIPTION_HERE
##### self.\_\_getitem\_\_
 	(i)
> METHOD_DESCRIPTION_HERE
##### self.\_\_int\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_float\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.mag
 	()
> METHOD_DESCRIPTION_HERE
##### self.magSq
 	()
> METHOD_DESCRIPTION_HERE
##### self.dir
 	()
> METHOD_DESCRIPTION_HERE
##### self.direction
 	()
> METHOD_DESCRIPTION_HERE
##### self.Set
 	(x, y)
> METHOD_DESCRIPTION_HERE
##### self.SetX
 	(x)
> METHOD_DESCRIPTION_HERE
##### self.SetY
 	(y)
> METHOD_DESCRIPTION_HERE
##### self.Copy
 	()
> METHOD_DESCRIPTION_HERE
##### self.Add
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.Sub
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.Multiply
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.Divide
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.IntDivide
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.Magnitude
 	()
> METHOD_DESCRIPTION_HERE
##### self.MagnitudeSquared
 	()
> METHOD_DESCRIPTION_HERE
##### self.SetMagnitude
 	(mag)
> METHOD_DESCRIPTION_HERE
##### self.SetMag
 	(mag)
> METHOD_DESCRIPTION_HERE
##### self.Limit
 	(maxValue)
> METHOD_DESCRIPTION_HERE
##### self.DirectionToPoint
 	(pointOfDirection)
> METHOD_DESCRIPTION_HERE
##### self.Direction
 	()
> METHOD_DESCRIPTION_HERE
##### self.Dot
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.Cross
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.GetEuclideanDistance
 	(pos)
> METHOD_DESCRIPTION_HERE
##### self.GetTaxicabDistance
 	(pos)
> METHOD_DESCRIPTION_HERE
##### self.GetEDistance
 	(pos)
> METHOD_DESCRIPTION_HERE
##### self.GetTDistance
 	(pos)
> METHOD_DESCRIPTION_HERE
##### self.Normalize
 	()
> METHOD_DESCRIPTION_HERE
##### self.RotateRadians
 	(angle, distanceToRotPoint=0, pointOfRot=None)
> METHOD_DESCRIPTION_HERE
##### self.RotateDegrees
 	(angle, distanceToRotPoint=0, pointOfRot=None)
> METHOD_DESCRIPTION_HERE
##### self.Rotate
 	(angle, distanceToRotPoint=0, pointOfRot=None, inDegrees=False)
> METHOD_DESCRIPTION_HERE
##### self.Heading
 	(inDegrees=False)
> METHOD_DESCRIPTION_HERE

# Vec3

> CLASS_DESCRIPTION_HERE

### Class Variables
	Vec3.origin = (0, 0, 0)

### Class Methods
	Vec3.Random(minX=1, maxX=1, minY=-1, maxY=1, minZ=-1, maxZ=1)
	Vec3.GetAngle(p1, p2, inDegrees=False)

### \_\_init\_\_
    x : REPLACE_WITH_TYPE
    y : REPLACE_WITH_TYPE
    z : REPLACE_WITH_TYPE
    lists=[] : REPLACE_WITH_TYPE

### Instance Variables
	self.x = x
	self.y = y
	self.z = z

### Methods
##### self.\_\_add\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_iadd\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_sub\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_isub\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_mul\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_imul\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_floordiv\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_ifloordiv\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_truediv\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_itruediv\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_mod\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_imod\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_pow\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_ipow\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_pos\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_neg\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_abs\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_floor\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_ceil\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_trunc\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_eq\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_ne\_\_
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.\_\_dir\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_str\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_round\_\_
 	(n=1)
> METHOD_DESCRIPTION_HERE
##### self.\_\_getitem\_\_
 	(i)
> METHOD_DESCRIPTION_HERE
##### self.\_\_int\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.\_\_float\_\_
 	()
> METHOD_DESCRIPTION_HERE
##### self.mag
 	()
> METHOD_DESCRIPTION_HERE
##### self.magSq
 	()
> METHOD_DESCRIPTION_HERE
##### self.dir
 	()
> METHOD_DESCRIPTION_HERE
##### self.direction
 	()
> METHOD_DESCRIPTION_HERE
##### self.Set
 	(x, y, z)
> METHOD_DESCRIPTION_HERE
##### self.SetX
 	(x)
> METHOD_DESCRIPTION_HERE
##### self.SetY
 	(y)
> METHOD_DESCRIPTION_HERE
##### self.SetZ
 	(z)
> METHOD_DESCRIPTION_HERE
##### self.Copy
 	()
> METHOD_DESCRIPTION_HERE
##### self.Add
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.Sub
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.Multiply
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.Divide
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.IntDivide
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.Magnitude
 	()
> METHOD_DESCRIPTION_HERE
##### self.MagnitudeSquared
 	()
> METHOD_DESCRIPTION_HERE
##### self.SetMagnitude
 	()
> METHOD_DESCRIPTION_HERE
##### self.Limit
 	(maxValue)
> METHOD_DESCRIPTION_HERE
##### self.DirectionToPoint
 	(pointOfDirection)
> METHOD_DESCRIPTION_HERE
##### self.Direction
 	()
> METHOD_DESCRIPTION_HERE
##### self.Dot
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.Cross
 	(vec)
> METHOD_DESCRIPTION_HERE
##### self.GetEuclideanDistance
 	(pos)
> METHOD_DESCRIPTION_HERE
##### self.GetTaxicabDistance
 	(pos)
> METHOD_DESCRIPTION_HERE
##### self.Normalize
 	()
> METHOD_DESCRIPTION_HERE
##### self.Rotate
 	(angle, distanceToRotPoint=0, pointOfRot=None, inDegrees=False)
> METHOD_DESCRIPTION_HERE

# Timer

> CLASS_DESCRIPTION_HERE

### Methods
##### self.Start
 	()
> METHOD_DESCRIPTION_HERE
##### self.GetDiff
 	()
> METHOD_DESCRIPTION_HERE
##### self.Stop
 	(log=None, extraData={}, printResult=True)
> METHOD_DESCRIPTION_HERE
##### self.LogResults
 	(log=None, extraData={})
> METHOD_DESCRIPTION_HERE
##### self.Record
 	(function, log=None, extraData={}, printResult=True, *args, **kwargs)
> METHOD_DESCRIPTION_HERE
##### self.GetAverage
 	(function, numOfIterations, log=None, extraData={}, printAllResults=False, printResult=True, *args, **kwargs)
> METHOD_DESCRIPTION_HERE


# def Lerp()
	(v0, v1, t)
> v0
> v1
> t

# def AddToListOrDict()
	(lists, obj, key=None)
> lists
> obj
> key=None

# def NowFormatted()
	(timeFormat="%d/%m/%y %H:%M:%S")
> timeFormat="%d/%m/%y %H:%M:%S"

# def GetAngle()
	(p1, p2, p3)
> p1
> p2
> p3

# def Constrain()
	(v, mini, maxi)
> v
> mini
> maxi

# def Map()
	(value, start1, stop1, start2, stop2, withinBounds=True)
> value
> start1
> stop1
> start2
> stop2
> withinBounds=True