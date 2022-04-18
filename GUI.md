# Globals

	RUNNING = True
	FPS = 60
	fontName = "arial"
	fontSize = 24
	width, height = 1280, 720
	centerOfScreen = (width // 2, height // 2)
	screen = pg.display.set_mode((width, height))
	
# ChangeFontName
> Changes the default font style
### Args
	name : string

# ChangeFontSize
> Changes the size of the default font size
### Args
	size : int

# ChangeScreenSize
> Change the width and height of the screen
### Args
	w : int
	h : int
	vsync : boolean = True
	flags : pygame Constants = None

# DrawVector
> Draw a vector 
### Args
	vector : Vec2
	colors : tuple of colors
	magnitude : int
	float = None
	directionPoint = centerOfScreen
	radius : int = 2
	surface : pg.Surface = screen


# DrawRectOutline
>Draw the outline of a rect
### Args
	color : tuple like data type
	rect : pg.Rect
	width : int = 1
	surface : pg.Surface = screen

# AlignText
> returns a rect for text to align it with another another rect
### Args
	rect : pg.Rect
	textSurface : pg.Surface
	alignment : string = "center"
	width : int = 2

# DrawRoundedRect
> draw a rect with round edges
### Args
	rect : pg.Rect
	colors : tuple of colors
	roundness : int = 2
	borderWidth : int = 2
	activeCorners : dict = {}
	surface : pg.Surface = screen
	drawBorder : boolean = True
	drawBackground : boolean = True

# MoveRectWithoutCenter
>return a rect that is moved with an offset
### Args
	startPos : tuple like data type
	startRect : pg.Rect

# DrawRectAlpha
> draw a rect with an alpha value
### Args
	surface : pg.Surface
	color : tuple like data types
	rect : pg.Rect

# DrawCircleAlpha
> draw a circle with an alpha value
### Args
	surface : pg.Surface
	color : tuple like data type
	center : tuple like data type
	radius : int


# DrawPolygonAlpha
> draw a polygon with an alpha value
### Args
	surface : pg.Surface
	color : tuple like data type
	points : list

# CircleLineSegmentIntersection
### Args
	circle_center : tuple like data type
	circle_radius : tuple like data type
	pt1 : tuple like data type
	pt2 : tuple like data type
	full_line = True
	tangent_tol : float = 1e-9

# RayCast
> returns a vector if a ray hits a wall otherwise returns None
### Args
	p1 : tuple like data type
	p2 : tuple like data type
	walls : list of tuple like data type

# Point
> Inherits from Vec2
### \_\_init\_\_
	x : int
	y : int
	color : tuple like data type
	radius : int
	name : string
	surface : string
	lists : list of lists

### Instance Variables
	self.name : string = name
	self.surface : pg.Surface = surface
	self.color : tuple like data type = color
	self.radius : int = radius

### Methods
	self.Draw() # draw a point on the screen

# Line
### \_\_init\_\_
	startPos : tuple like data types
	endPos : tuple like data types
	color : tuple like data types
	startPointRadius : int = 3
	endPointRadius : int = 3
	aa : boolean = False
	name : string = ""
	surface : pg.Surface = screen
	lists : list = [lines]

### Instance Variables
	self.start = Point(startPos[0], startPos[1], color, startPointRadius, surface, lists=[])
	self.end = Point(endPos[0], endPos[1], color, endPointRadius, surface, lists=[])
	self.name = name
	self.surface = surface
	self.startPos = (self.start.x, self.start.y)
	self.endPos = (self.end.x, self.end.y)
	self.color = color
	self.aa = aa

### Methods
	self.Draw() # draws the line on the screen

# Polygon
### \_\_init\_\_
	center : tuple of data type
	numOfSides : int
	color : tuple like data type
	lineSize : 	int
	drawCenter : boolean = False
	drawLineCircle : boolean = False
	rotAngle : int = 0
	pointRadius : int = 2
	sidePoints : list = []
	name : string = ""
	surface : pg.Surface = screen
	lists : list of lists = [polygons]

### Instance Variables
	self.surface = screen
	self.name = name
	self.pointRadius = pointRadius
	self.numOfSides = numOfSides
	self.color = color
	self.lineSize = lineSize
	self.rotAngle = rotAngle
	self.center = Point(center[0], center[1], self.color, self.pointRadius, lists=[])
	self.drawCenter = drawCenter
	self.drawLineCircle = drawLineCircle
	self.sidePoints = sidePoints
	self.pixels = []
	self.checkPos = [(self.center.x, self.center.y)]

### Instance Methods
	self.CreateSides()
	self.Fill()
	self.Draw()
	self.ChangeNumOfSides(numOfSides)
	self.MoveShape(centerPos)
	self.ChangeLineSize(lineSize)
	self.ChangeColor(color)
	self.ChangeRotAngle(rotAngle)
	self.ChangePointRadius(pointRadius)

> draws a polygon on the screen

# Box
>Draw a box on the screen
### \_\_init\_\_
	rect : pg.Rect
	colors : tuple of colors : (backgroundColor, borderColor)
	name : string = ""
	surface : pg.Surface = screen
	drawData : dict = {}
	lists : list of lists = [allBoxs]
	
### Instance Variables
	self.rect = pg.Rect(rect)
	self.backgroundColor = colors[0]
	self.borderColor = colors[1]
	self.name = name
	self.surface = surface
	self.drawData = drawData
	self.disabled = drawData.get("disabled", False)
	self.drawBorder = drawData.get("drawBorder", True)
	self.drawBackground = drawData.get("drawBackground", True)
	self.roundedCorners = drawData.get("roundedCorners", False)
	self.borderWidth = drawData.get("borderWidth", 1 if self.roundedCorners else 2)
	self.roundness = drawData.get("roundness", 4)
	self.activeCorners = drawData.get("activeCorners", {})
#### drawData
	disabled : boolean
	drawBorder : boolean
	darBackground : boolean
	roundedCorners : boolean
	borderWidth : int
	roundness : int
	activeCorners : dict : topLeft, topRight, bottomRight, bottomLeft

### Methods
	self.Draw() # calls DrawBackground and DrawBorder
	self.DrawBackground() # draw the background
	self.DrawBorder() # draw the border
	self.UpdateRect(rect) # update the rect 

# Label
> Inherits from Box
> Display text on the screen
### \_\_init\_\_
	 rect : pg.Rect
	 colors : tuple of colors : (backgroundColor, borderColor)
	 text : string = ""
	 surface : pg.Surface = screen
	 drawData : dict = {}
	 textData : dict = {}
	 lists = [allLabels]

### Instance Variables
	self.text = str(text)
	self.fontSize = textData.get("fontSize", fontSize)
	self.fontName = textData.get("fontName", fontName)
	self.fontColor = textData.get("fontColor", white)
	self.alignText = textData.get("alignText", "center")
	self.fitRectToText = textData.get("fitRectToText", False)

	self.scrollLevel = 0
	self.minWidth, self.minHeight = self.rect.w, self.rect.h

#### textData
	fontSize : int
	fontName : string
	fontColor : tuple like data type
	alginText : string : format : "{horizontal}-{vertical}
	- horizontal : "center", "left", "right"
	- vertical : "center", "top", "bottom"
	fitRectToText : boolean

### Methods
	self.CreateTextObjects(recursive=False, minWidth=None, minHeight=None) # create a list of text objects from a sinlge line of text
	self.Draw(byPassRectCheck=False) # calls drawBackground, drawBorder, drawText
	self.DrawText(byPassRectCheck=False) # draw
	self.UpdateText(text) # update text
	self.UpdateRect(rect) # update rect


# Hint
> inherits from Label
> shows a hint for the function of a button
### \_\_init\_\_
	rect : pg.Rect
	colors : tuple of colors : (backgroundColor, borderColor)
	parent : Button
	text : string
	delay : int : in microseconds
	name : string
	surface : pg.Surface
	drawData : dict
	textData : dict
### Instance Variables
	self.parent = parent
	self.delay = Constrain(delay, 0, 60000000)
	self.startTime = dt.datetime.now()
	self.hasStartTimeUpdated = False
	self.showHint = False

### Methods
	self.Draw() # draw the hint
	

# TextInputBox
> inherits from Label
> allows the user to input text
### \_\_init\_\_
	rect : pg.Rect
	colors : tuple of colors : (backgroundColor, borderColor)
	splashText : string
	name : string
	surface : pg.Surface
	drawData : dict
	textData : dict
	inputData : dict
	lists : list of lists

### Instance Variables	
	self.splashText = splashText # text to promt the user what to type
	self.ogBackgroundColor = self.backgroundColor # orignal background color
	self.inactiveColor = colors[1]
	self.activeColor = colors[2]

	self.input = "" # the text that the user will change

	self.headerFontColor = textData.get("headerFontColor", self.fontColor)
	self.headerAlignText = textData.get("headerAlignText", "center")
	self.headerOffSet = textData.get("headerOffSet", [0, 0])

	self.growRect = drawData.get("growRect", False)
	self.header = drawData.get("header", False)
	self.replaceSplashText = drawData.get("replaceSplashText", True)
	self.CursorTime = drawData.get("CursorTime", self.DefaultCursorTime)

	self.darkenPercentage = drawData.get("darkenPercentage", 80)

	self.charLimit = inputData.get("charLimit", -1)

	self.nonAllowedKeysFilePath = inputData.get("nonAllowedKeysFilePath", None)
	self.allowedKeysFilePath = inputData.get("allowedKeysFilePath", None)
	self.closeOnMissInput = inputData.get("closeOnMissInput", True)

	self.nonAllowedKeys = set() # a set of chars that can not be input
	self.allowedKeys = set() # a set of chars that can be input

	self.pointer = len(self.text) # the pointer location
	
	self.active = False # is the textbox currently active

	self.textSurface = self.font.render(str(self.text), True, self.fontColor)
	self.textRect = AlignText(self.rect, self.textSurface, self.alignText, self.borderWidth)

		self.t = 0
		self.step = 0.05

#### drawData
	growRect : boolean # grow the rect when text goes outside the limits of the rect
	header : string # the header text
	replaceSplashText : boolean # replace the splash text when typing or keep it and just add text after it
	CursorTime : function # the function must return a boolean, it is used to determine when the text pointer is shown, default is 2 seconds
	self.darkenPercentage : int # between 0-100 how much the background color is darkened by when the text box is being used

#### textData
	headerFontColor : tuple like data type
	headerAlignText : string
	headerOffSet : tuple like data type : [x, y]

#### inputData
	charLimit : int # how many characters are allowed in the text box
	nonAllowedKeysFilePath : string : the file path to keys that are not allowed to be used
	allowedKeysFilePath : string : the file path to keys that are allowed to be used
	closeOnMissInput : boolean : stop reciving text if the user clicks anywhere other than the textbox rect

### Methods
	self.MakeHeader() # create the header if self.header has text
	self.GetKeys() # add chars to allowed and non-allowed sets from a file
	self.HandleEvent(event) # hanldes all user events
	self.HandleKeyBoard(event) # if the user is typing
	self.FilterText(key) # is the key being pressed allowed to be input into the textbox
	self.Draw() # draw the text box
	self.DeafaultCursorTime() # returns True every 2 seconds
	self.UpdateText(text) # change the text

# Button
> inherits from Label
### \_\_init\_\_
	rect : pg.Rect
	colors : tuple of colors
	onClick : function # what happens when the button is pressed
	onClickArgs : list : list of arguments for onClick function
	text : string
	name : string
	surface : pg.Surface
	drawData : dict
	textData : dict
	inputData : dict
	lists : list of lists
	onRelease : function # what happens when the button is released
	onReleaseArgs : list : list of arguments for onReleasefunction

### Instance Variables
	self.onClick = onClick # function call when presseed
	self.onClickArgs = onClickArgs # function argumetns when pressed
	self.onRelease = onRelease # function call when released
	self.onReleaseArgs = onReleaseArgs # function argumetns when released

	self.disabled = False # can the button be pressed
	self.active = inputData.get("active", False)
	self.result = None # out of onClick or onRelease function

	self.backgroundColor = colors[0]
	self.ogBackgroundColor = self.backgroundColor
	self.inactiveColor = colors[1]
	self.activeColor = colors[2]
	self.borderColor = self.inactiveColor
	self.toggle = inputData.get("toggle", False)

	self.hint = drawData.get("hint", None) # Hint obj 

	self.darkenPercentage = drawData.get("darkenPercentage", 80)

	self.keyBinds = inputData.get("keyBinds", {"activeType": pg.MOUSEBUTTONDOWN, "active": 1, "releaseType": pg.MOUSEBUTTONUP, "nameType": "mouse"})

	self.t = 0
	self.step = 0.05

#### drawData
	darkenPercentage : int : bewtween 0-100 how much the background darkens when hovered over
#### inputData
	active : boolean : is the button active when created
	toggle : boolean : is the button toggleable
	keyBinds : dict : {"activeType" : pg.event, "active": pg.KEY or pg.MOUSEBUTTON, "releaseType": pg.event, "nameType": "mouse" or "key"}

### Methods
	self.Draw() # draw the button
	self.HandleEvent(event) # handle user events
	self.Click() # what happens when the button is clicked
	self.Release() # what happens when the button is released


# Slider
> inherits from Label
### \_\_init\_\_
	rect : pg.Rect
	colors : tuple of colors
	name : string
	surface : pg.Surface
	drawData : dict
	textData : dict
	intputData : dict
	buttonData : dict
	lists : list of lists

### Instance Variables
	self.isVertical = inputData.get("isVertical", True if self.rect.w < self.rect.h else False)
	self.startingValue = inputData.get("startingValue", 0)
	self.onValueChange = inputData.get("onValueChange", None) # function that gets called when the slider is moved
	self.sliderButtonSize = drawData.get("sliderButtonSize", [self.rect.w / 10, self.rect.h] if not self.isVertical else [self.rect.w, self.rect.h / 10])

	self.buttonData = buttonData

	self.headerFontColor = textData.get("headerFontColor", self.fontColor)
	self.headerAlignText = textData.get("headerAlignText", "center")
	self.headerOffSet = textData.get("headerOffSet", [0, 0])

	self.header = drawData.get("header", False)#
#### drawData
	header : string # the header text
#### textData
	headerFontColor : tuple like data type
	headerAlignText : string : "{horizontal}:{vertical}"
	- horizontal : "center", "left", "right"
	- vertical : "center", "top", "bottom"
	headerOffSet : tuple like data type : [x, y]
#### buttonData
	backgroundColor : tuple like data type
	inactiveColor : tuple like data type
	activeColor : tuple like data type
	text : string
	drawData : dict
	textData : dict
	inputData : dict
### Methods
	self.MakeHeader() # create the header if self.header is a string
	self.CreateSliderButton() # create the slider button
	self.GetMousePos() # sets the starting position of the mouse and the slider button rect
	self.Draw() # draw the slider to the screen
	self.HandleEvent(event) # handle the user events
	self.GetValue(n=3) # n is an int to round the slider value too returns the slider value
	self.SetValue(value) # set the slider value
	
# ScrollBar

# ProgressBar

# MessageBox

# HyperLink
> inherits from Button
> when the pressed opens a link to a url in the preferred browser
### \_\_init\_\_
	rect : pg.Rect
	colors : tuple of colors
	url : string # the url of the hyperlink
	text : string # if none the url of the hyperlink is used
	name : string
	surface : pg.Surface
	drawData : dict
	textData : dict
	inputData : dict
	lists : list of lists

### Methods
	self.OpenLink(url) # when called opens the link the url passed in

# Switch

# MultiselectButton

# Collection
> list of objects

### \_\_init\_\_
	objects : list : objects to be added to the collection
	name : string
	lists : list of lists
### Instance Variables
	self.objects = objects
	self.name = name

### Methods
	self.append(obj) # add an object to self.objects
	self.remove(obj) # remove an object from self.objects if it is in the list
	self.Draw() # draw all the objects in self.objects
	self.HanldeEvent(event) # handle events for each object in self.objects if the object has the method HandleEvent

# ExpandableMenu

# DrawAllGUIObjects
> Draws each object to the screen

# HandleGUI
> handles the event of each object