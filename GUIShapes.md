# Shape
	(center : tuple like data type, sideLength : int, color : tuple like data type, rotAngle : int = 0, sidePoints : list of points = 0, name : string = "", lists : list = [])

> Basic container for a shape

	self.center = center
	self.sideLength = sideLength
	self.color = color
	self.rotAngle = rotAngle
	self.name = name

# Triangle
	(center : tuple like data type, sideLength : int, color : tuple like data type, rotAngle : int = 0, sidePoints : list = [], pointRadius : int, float = 2, name : string = "", lists : list = [triangles])

> A triangle container

	self.body = PolyGon(self.center, 3, self.color, self.sideLength, self.rotAngle, sidePoints=sidePoints, pointRadius = pointRadius, lists=[])

# Square
	(center : tuple like data type, sideLength : int, color : tuple like data type, rotAngle : int = 0, sidePoints : list = [], name : string = "", lists : lists = [squares])
> A square container
			
	self.body = Polygon(self.center, 4, self.color, self.sideLength, self.rotAngle, sidePoints=sidePoints, lists=[])

# DrawShapes
> Draw triangles and squares

