

# Color

> A representation of RGBA color

## Class Variables
	Color.mode = (0, 255)
	Color.allColors = []

## Class Methods
### Color.ChangeMode
(mode)
> Change the mode for each color and update each color to the new mode
### Color.HSVToRGB
(hue, sat, value)
> Return an RGB Color from a HSV Color
### Color.RGBToHex
(color)
> Convert an RGB color to a Hexadecimal string
### Color.HexToRGB
(hexString)
> Convert a Hex string to an RGB Color

## \_\_init\_\_
    color : tuple

## Instance Variables
	self.r : float = color[0]
	self.g : float = color[1]
	self.b : float = color[2]
	self.a : float = color[3]  # default is 255 if length of color tuple is only 3

## Methods
### self.Mode
 (prevMode)
> Change the range of color default is 0-255
### self.\_\_add\_\_
 (c)
> Returns a new Color of a Color + Color 
### self.\_\_sub\_\_
 (c)
> Returns a new Color of a Color - Color 
### self.\_\_mul\_\_
 (c)
> Returns a new Color of a Color * Color 
### self.\_\_floordiv\_\_
 (c)
> Returns a new Color of a Color // Color 
### self.\_\_truediv\_\_
 (c)
> Returns a new Color of a Color / Color 
### self.\_\_mod\_\_
 (c)
> Returns a new Color of a Color % Color 
### self.\_\_pow\_\_
 (c)
> Returns a new Color of a Color ** Color
### self.\_\_eq\_\_
 (c)
> Returns Color == Color
### self.\_\_ne\_\_
 (c)
> Returns Color != Color
### self.\_\_dir\_\_
 
> Returns a dictionary representation of the color
### self.\_\_str\_\_
 
> Returns a string representation of the color
### self.ChangeBrightness
 (percentage)
> Percentage is between 0, 100 changes each channel of the color by the percentage, lower values are darker colors
### self.\_\_invert\_\_
 
> Return the inverse the Color ~Color
### self.Copy
 
> Return a copy of the color
### self.Invert
 
> Return the inverse the Color
### self.Lerp
 (c, t)
> Linearly interpolates between the current value for each channel and each channel in c by time value of t
### self.AsHex
 
> Returns a Hex string for the Color
### self.hex
 
> Returns a Hex string for the Color
### self.Hex
 
> Returns a Hex string for the Color


# def RandomColor()
	(minR = 0, minG = 0, minB = 0, maxR = 255, maxG = 255, maxB = 255)
> minR = 0 : int
> minG = 0 : int
> minB = 0 : int
> maxR = 255 : int
> maxG = 255 : int
> maxB = 255 : int

> Returns a random Color within the bounds
# def LerpColorElement()
	(minColorElement, maxColorElement, t)
> minColorElement : int
> maxColorElement : int
> t : float

> Linearly interpolate between a channel of two Colors


# Predefined Colors
- white      = (255, 255, 255)
- black      = (0  , 0  , 0  )
- lightGray  = (205, 205, 205)
- darkGray   = (55 , 55 , 55 )
- gray       = (100, 100, 100)
- darkWhite  = (215, 215, 215)
- lightBlack = (35 , 35 , 35 )
- red        = (255, 0  , 0  )
- green      = (0  , 255, 0  )
- blue       = (0  , 0  , 255)
- lightRed   = (255, 41 , 41 )
- lightGreen = (41 , 255, 41 )
- lightBlue  = (4  , 179, 255)
- darkRed    = (165, 0  , 0  )
- darkGreen  = (0  , 100, 0  )
- darkBlue   = (0  , 0  , 139)
- yellow     = (255, 255, 0  )
- magenta    = (255, 0  , 255)
- cyan       = (0  , 255, 255)
- orange     = (255, 145, 0  )
- pink       = (255, 4  , 179)
- brown      = (56 , 27 , 8  )
- purple     = (128, 0  , 128)
- olive      = (128, 128, 0  )
- beige      = (245, 245, 220)
- tan        = (210, 180, 140)
- peach      = (255, 153, 102)
- bloodRed   = (153, 25 , 25 )

