
# Color
### Class Variables
	Color.mode = (0, 255) # the range of values to use for each color
	Color.allColors = [] # all colors

### Class Methods
	Color.Change(mode) # change the mode for each color and update each color to the new mode
	Color.HSVToRGB(hue, sat, value) # return an RGB Color from a HSV Color
	Color.RGBToHex(color) # convert an RGB color to a Hexadecimal string
	Color.HexToRGB(hexString) # convert a Hex string to an RGB Color

### Instance Variables
	self.r = color[0] # first value in a tuple or similar data type is the R value
	self.g = color[1] # second value in a tuple or similar data type is the G value
	self.b = color[2] # third value in a tuple or similar data type is the B value

	self.a = color[3] # if the color input has 4 values the fourth is assumed to be the alpha

#### Operations:
	addition
	subtraction
	multiplication
	floor division
	true division
	modulus
	exponent
	is equal
	not equal
	invert

### Methods
	self.ChangeBrightness(percentage) # percentage is between 0, 100 changes each channel of the color by the percentage, lower values are darker colors
	self.Copy() # return a copy of the color
	self.Lerp(c, t) # c is a tuple or similar data type, Linearly interpolates between the current value for each channel and each channel in c by time value of t


# RandomColor 
	(minR=0,
	minG=0,
	minB=0,
	maxR=255,
	maxG=255,
	maxB=255)
> returns a random color between the specified values

# LerpColorElement
	(minColorElement, maxColorElement, t)
> Linearly interpolates between minColorElement and maxColorElement by time value t

# Predefined Colors
	white      = (255, 255, 255)
	black      = (0  , 0  , 0  )
	lightGray  = (205, 205, 205)
	darkGray   = (55 , 55 , 55 )
	gray       = (100, 100, 100)
	darkWhite  = (215, 215, 215)
	lightBlack = (35 , 35 , 35 )
	red        = (255, 0  , 0  )
	green      = (0  , 255, 0  )
	blue       = (0  , 0  , 255)
	lightRed   = (255, 41 , 41 )
	lightGreen = (41 , 255, 41 )
	lightBlue  = (4  , 179, 255)
	darkRed    = (165, 0  , 0  )
	darkGreen  = (0  , 100, 0  )
	darkBlue   = (0  , 0  , 139)
	yellow     = (255, 255, 0  )
	magenta    = (255, 0  , 255)
	cyan       = (0  , 255, 255)
	orange     = (255, 145, 0  )
	pink       = (255, 4  , 179)
	brown      = (56 , 27 , 8  )
	purple     = (128, 0  , 128)
	olive      = (128, 128, 0  )
	beige      = (245, 245, 220)
	tan        = (210, 180, 140)
	peach      = (255, 153, 102)
	bloodRed   = (153, 25 , 25 )