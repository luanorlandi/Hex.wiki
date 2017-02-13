This page will explain some concepts in the field of analytical geometry, and also how these concepts was structured in the code.

The focus here will be a click/tap on screen to press a button.

# Vector

A vector indicates where a point is the space, in a reference to the origin (0, 0). As the game is 2D, it will have the x and y coordinates.

![V = (x, y)](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/vector.png)

## Creating vectors

The following code creates some vector.

```lua
Vector = {}
Vector.__index = Vector

function Vector:new(a, b)
	local V = {}
	setmetatable(V, Vector)
	
	V.x = a
	V.y = b
	
	return V
end

local pos = Vector:new(1, -2)
local size = Vector:new(3, 3)
```

The game world have the origin in the window center. So these vectors might say that something is at the position of 1 unit up and 2 units left (one unit can be 10 pixels, but here we are just using a generic unit), and size of 3 units.

# Rectangle

Storing one vertex and the rectangle's center position is enough to represent a rectangle. It can be any vertex, but to maintain a pattern we will always save the top right vertex position.

However, the vertex position can't be in reference to the origin, but to the rectangle's center. See the imagine below:

![Fail to load image :(](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/rectangle2.png)

***
Note that the rectangle rotation is not considered in this way. We will only use rectangles with horizontal and vertical edges.
***

The three other vertices can be obtained by changing the signal in each coordinate.

## Creating rectangles

With the vectors already defined, we can use them to create rectangles. See the code below:

```lua
Rectangle = {}
Rectangle.__index = Rectangle

function Rectangle:new(c, v)
	local R = {}
	setmetatable(R, Rectangle)
	
	R.center = Vector:new(c.x, c.y)
	R.size = Vector:new(v.x, v.y)
	
	return R
end

-- create 2 rectangles with the same shape, but different positions
local size = Vector:new(1, 2)
local A = Rectangle:new(Vector:new(1, 1), size)
local B = Rectangle:new(Vector:new(1, -2), size)
```

# Button Selection

Detecting if a user selected a button is just like a collision. We can use invisible objects to handle the collision. This object have a much simple shape, like circles, triangles or rectangles.

Here we use rectangles. A button selection happens when the cursor/touch click/tap the screen, where the button to be detected if was pressed is a rectangle and the click/tap is a point.

To check a collision of a point with a rectangle we first need 2 vertices of the rectangle, the top right (PA) and bottom left (PB).

For the point to be inside, it needs to be between the vertical edges (PA.x, PB.x) and horizontal edges (PA.y and PB.y). Look the image below:

![Fail to load image :(](https://github.com/luanorlandi/Swift-Space-Battle/blob/master/wiki/collisionPoint.png)

The code for this:

````lua
function Rectangle:pointInside(p)
	local PA = Vector:new(self.center.x + self.size.x, self.center.y + self.size.y)
	local PB = Vector:new(self.center.x - self.size.x, self.center.y - self.size.y)

	if PA.x > p.x and PB.x < p.x then
		if PA.y > p.y and PB.y < p.y then
			return true
		end
	end
	
	return false
end
```

Here is a example using everything said in this page. Beware that the buttons in [Hex](https://github.com/luanorlandi/Hex) is actually more complex, it needs other things like a image to display.

```lua
function buttonAction()
    -- code for the button action here
end

function checkSelect(area, pos)
    if area:pointInside(pos) then
        buttonAction()
    end
end

local pos = Vector:new(2, 3)
local size = Vector:new(2, 2)
local buttonArea = Rectangle:new(pos, size)

local touchPos = Vector:new(1, 2)
checkSelect(buttonArea, touchPos) -- this is inside the area

touchPos = Vector:new(0, 1)
checkSelect(buttonArea, touchPos) -- this is NOT inside the area
```