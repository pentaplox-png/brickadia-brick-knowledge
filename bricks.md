# Every Brickadia Brick - What Each One Does

New to Brickadia? This is a beginner's guide to every brick in the game: what each one does, in plain words, no experience needed. It is part of the Brickadia Brick Knowledge repo. If you later want the full detail on exactly how each brick connects to others, that lives in the main documentation page (index.html).

## Physics (78 bricks)

Moving parts: joints that connect builds together, wheels, and flying parts. Most of these are physical pieces you build with, not wire gates.

### Joints

- **Bearing** - A joint that lets the attached part spin freely around one axis, like a hinge for wheels and rotors.
- **Bearing (Motor)** - A powered bearing that spins the attached part on its own, no pushing needed.
- **Bearing (Rigid)** - A bearing that drives the attached part to a target angle and holds it there instead of letting it spin freely.
- **Bearing (Servo)** - A bearing that carefully turns the attached part to an exact angle you choose.
- **Socket** - A joint that lets the attached part pivot in several directions at once, like a ball-and-socket joint.
- **Slider** - A joint that lets the attached part slide back and forth along a straight track.
- **Slider (Motor)** - A powered slider that pushes the attached part along its track on its own.
- **Slider (Rigid)** - A slider that drives the attached part to a target spot on its track and holds it there.
- **Slider (Servo)** - A slider that carefully moves the attached part to an exact position on its track.
- **Wheel Joint** - The axle joint a wheel mounts onto, with settings for driving, steering, and suspension.
- **Physics Wheel Joint** - A wheel mount that is simulated by the physics system, giving a bouncier, more physical suspension feel.

### Micro Joints

- **Micro Bearing** - A tiny version of the Bearing, for small builds: lets the attached part spin freely.
- **Micro Bearing (Rigid)** - A tiny rigid bearing: drives the attached part to a target angle and holds it there.
- **Micro Motor** - A tiny powered joint that spins the attached part on its own.
- **Micro Physics Wheel Joint** - A tiny version of the physics-simulated wheel mount.
- **Micro Servo** - A tiny servo joint that turns the attached part to an exact angle you choose.
- **Micro Slider** - A tiny version of the Slider: lets the attached part slide along a straight track.
- **Micro Slider (Motor)** - A tiny powered slider that pushes the attached part along its track.
- **Micro Slider (Rigid)** - A tiny rigid slider: drives the attached part to a target spot on its track and holds it there.
- **Micro Slider (Servo)** - A tiny servo slider that moves the attached part to an exact position on its track.
- **Micro Socket** - A tiny version of the Socket, pivoting in several directions at once.
- **Micro Wheel Joint** - A tiny version of the Wheel Joint, for small vehicles.

### Wheels

Wheels are looks, mostly: pick the style you like and mount it on a wheel joint.

- **Caster** - A small swiveling caster wheel, like the ones on office chairs and carts.
- **Go-Kart** - A go-kart style wheel.
- **Landing Gear A** - An aircraft landing gear wheel.
- **Railroad A** - A train wheel, shaped for running on rails.
- **Skateboard** - A skateboard wheel.
- **Deep A** - A deep-dish style wheel, variant A.
- **Deep B** - A deep-dish style wheel, variant B.
- **Deep C** - A deep-dish style wheel, variant C.
- **Dog Dish A** - A classic dog-dish hubcap style wheel.
- **Dollar Sign** - A wheel with a dollar-sign spoke design.
- **Wagon A** - A wagon style wheel, variant A.
- **Wagon B** - A wagon style wheel, variant B.
- **Whitewall A** - A classic whitewall tire, variant A.
- **Whitewall B** - A classic whitewall tire, variant B.
- **Muscle A** - A muscle-car style wheel, variant A.
- **Muscle B** - A muscle-car style wheel, variant B.
- **Racing A** - A racing style wheel, variant A.
- **Racing B** - A racing style wheel, variant B.
- **Sport A** - A sport style wheel, variant A.
- **Sport B** - A sport style wheel, variant B.
- **Sport C** - A sport style wheel, variant C.
- **Sport D** - A sport style wheel, variant D.
- **Super A** - A performance style wheel, variant A.
- **Super A (Inverted)** - The Super A wheel, flipped to face the other way.
- **Super B** - A performance style wheel, variant B.
- **Salad-Spinner** - A novelty wheel with a salad-spinner look.
- **Salad-Spinner (Inverted)** - The Salad-Spinner wheel, flipped to face the other way.
- **Stance A** - A stance style wheel, variant A.
- **Stance B** - A stance style wheel, variant B.
- **Stance C** - A stance style wheel, variant C.
- **Steel A** - A plain steel style wheel, variant A.
- **Steel B** - A plain steel style wheel, variant B.
- **Tuner A** - A tuner style wheel, variant A.
- **Tuner B** - A tuner style wheel, variant B.
- **Tuner C** - A tuner style wheel, variant C.
- **Tuner C (Inverted)** - The Tuner C wheel, flipped to face the other way.
- **Tuner D** - A tuner style wheel, variant D.
- **Tuner E** - A tuner style wheel, variant E.
- **Tuner F** - A tuner style wheel, variant F.
- **Off-Road A** - A chunky off-road wheel, variant A.
- **Off-Road B** - A chunky off-road wheel, variant B.
- **Tracked A** - A tread-style wheel for tracked vehicles like tanks.
- **Tracked Sprocket A** - The drive sprocket that moves a tracked vehicle's tread.
- **Truck A** - A heavy truck style wheel, variant A.
- **Truck B** - A heavy truck style wheel, variant B.
- **Truck C** - A heavy truck style wheel, variant C.

### Flight

- **2x2 Thruster** - A thruster that pushes whatever it is attached to, used to make builds fly or give them a boost.
- **2x4 Aerodynamic Surface** - A small wing surface: it makes lift as air flows over it and can be steered by wires, like a plane's wing flap.
- **2x8 Aerodynamic Surface** - A medium wing surface that makes lift and can be steered by wires.
- **4x8 Aerodynamic Surface** - A large wing surface that makes lift and can be steered by wires.
- **4x16 Aerodynamic Surface** - The largest wing surface, for big aircraft builds.
- **2x4f Vertical Aerodynamic Surface** - A small upright wing surface, like a tail fin: it pushes sideways and helps steer flying builds left and right.
- **2x8f Vertical Aerodynamic Surface** - A medium upright wing surface for sideways lift and steering.
- **4x8f Vertical Aerodynamic Surface** - A large upright wing surface for sideways lift and steering.
- **4x12f Vertical Aerodynamic Surface** - The largest upright wing surface, for big aircraft builds.

### Physics Objects

- **Ball (Resizable)** - A physics ball you can resize. It rolls, bounces, and can be knocked around the world.

## Mechanics (25 bricks)

Interactive building blocks: spawn points, buttons, seats, speakers, vehicle control parts, hazards, and weapons.

### Gameplay

- **Bot Spawnpoint** - The spot where bots appear in the world.
- **Checkpoint** - A point on a course: when a player reaches it, their progress is recorded.
- **Goalpoint** - The finish point of a course or race.
- **Prefab Spawn Point** - A spot where a saved build (a prefab) can be brought into the world.
- **Spawnpoint** - The spot where players appear when they join or respawn.

### Interactive

- **Button** - A button players can press, handy for triggering wires.
- **Square Button** - A square version of the Button.
- **Target** - A target that reacts when it gets hit, like a shooting-range target.
- **Toggle Switch** - A switch that stays on after you flip it, and off after you flip it again.

### Seats

- **Seat** - A seat a player can sit in to control a vehicle or machine. It has settings for the camera and for flying controls, and it tells your wires who is sitting in it and whether anyone is sitting there at all.

### Audio

- **1x1f Speaker** - A small speaker brick that plays sound out into the world around it.
- **2x2f Speaker** - A larger speaker brick that plays sound out into the world around it.

### Control Units

- **Gyroscope** - Helps keep a vehicle level and steady by pushing back against tipping and spinning, and it can be driven by wires.
- **Seat Control Splitter** - Takes what the seated player is doing with their keyboard and mouse - moving, looking, clicking, scrolling - and hands each action to your wires as its own separate signal.
- **Vehicle Engine** - The brain of a vehicle. One brick drives the wheels, thrusters, gyroscopes, and wing surfaces, with a long list of settings for how the vehicle handles on the ground, in the air, and in water.
- **Vehicle Engine (Slim)** - A slimmer version of the Vehicle Engine, for smaller builds.
- **Weight Brick** - A brick whose weight you can adjust. Use it as ballast to balance vehicles and other builds.

### Zone Projector

- **2x2f Zone Projector** - Projects an invisible trigger area into the world. The Zones wire gates (in Wires - Gameplay) react when players, bricks, or other things enter or leave that area.

### Hazards

- **1x1f Spike Plate** - A small flat plate of spikes that hurts players who touch it.
- **2x2 Spike** - A block of spikes that hurts players who touch it.
- **2x2f Spike Plate** - A flat plate of spikes that hurts players who touch it.
- **4x4 Spike** - A large block of spikes that hurts players who touch it.
- **4x4f Spike Plate** - A large flat plate of spikes that hurts players who touch it.
- **Spike** - A single spike that hurts players who touch it.

### Weaponry

- **2x2 Cannon** - A mounted cannon that fires projectiles.

## Wires - Circuits (132 bricks)

The thinking parts of a circuit: yes/no logic, comparisons, timing, loops, and math. Signals travel along wires between these bricks; some bricks just pass values along, and others fire a trigger that makes things happen.

### Organization

- **Microchip** - A container that holds a whole circuit inside a single brick, keeping big builds tidy. Chips can even hold other chips.
- **Microchip Input** - A doorway on a Microchip: it brings a value or signal from outside the chip into the circuit inside.
- **Microchip Output** - A doorway on a Microchip: it sends a value or signal from inside the chip out to the rest of your build.
- **Rerouter** - A pass-through point that lets you bend and tidy your wire paths. It changes nothing; the signal just passes through.

### Logic

These work with yes/no answers. They are the basic building blocks of decision-making in a circuit.

- **NOT** - Flips a yes/no answer: yes becomes no, and no becomes yes.
- **AND** - Answers yes only when both of its inputs are yes.
- **OR** - Answers yes when either input is yes, or both are.
- **XOR** - Answers yes when exactly one of its two inputs is yes, but not both.
- **NAND** - The opposite of AND: it answers no only when both inputs are yes, and yes otherwise.
- **NOR** - The opposite of OR: it answers yes only when both inputs are no.

### Comparison

- **Equal** - Answers yes when two values are the same.
- **Not Equal** - Answers yes when two values are different.
- **Greater** - Answers yes when the first value is bigger than the second.
- **Greater/Equal** - Answers yes when the first value is bigger than the second, or the same as it.
- **Less** - Answers yes when the first value is smaller than the second.
- **Less/Equal** - Answers yes when the first value is smaller than the second, or the same as it.
- **Nearly Equal** - Answers yes when two numbers are close enough to each other, within a small margin you choose.

### Control Flow

- **Branch** - A fork in the road for trigger signals: it sends the flow down one of two paths depending on a yes/no input.
- **Union** - Merges several trigger paths into one, so a trigger arriving on any of them carries on to the next step.
- **Select** - A chooser: it passes on one of two values, picked by a yes/no input.
- **Swap** - Swaps two values around, so each one comes out where the other went in.
- **Toggle** - Every time it gets a trigger, it flips its answer between on and off, like a light switch.
- **Counter** - Counts up one step per trigger (0, 1, 2, and so on), then wraps back to the start after the top number you set.
- **Edge Detector** - Notices the exact moment a yes/no signal changes, and gives a quick pulse when it turns on and another when it turns off.
- **Edge Detector (Exec)** - Watches a number and fires a trigger when the number starts rising or starts falling.
- **Change Detector** - Answers yes whenever the value fed into it has changed since a moment ago.
- **Change Detector (Exec)** - Sends a trigger whenever the value fed into it changes.
- **Change Detector (Array/Map)** - Sends a trigger whenever a connected list or dictionary (see Wires - Data) gets changed.

### Timing

- **Buffer (Ticks)** - Holds a value back by a set number of ticks (a tick is one tiny step of game time). It is also the safe way to loop a signal back into itself.
- **Buffer (Seconds)** - Holds a value back by a set number of seconds.
- **Queue (Ticks)** - A waiting line for signals: it holds them and lets them through one at a time, spaced out in ticks.
- **Queue (Seconds)** - A waiting line for signals: it holds them and lets them through one at a time, spaced out in seconds.
- **Clock** - A metronome: it sends a trigger pulse over and over, at a pace you set.
- **Stopwatch** - Tracks how much time has passed. You can restart it, pause it, and resume it, and it can tell you the time so far and when the time is up.
- **Tween** - Smoothly glides a value from where it is to a target over a set time, and sends a trigger when it arrives. Great for smooth motion.
- **Dampen** - Smooths out jumpy changes: instead of snapping, its output eases toward the new value, like a camera gliding into place.
- **Date Time** - Gives you the current date and time.
- **Server Uptime** - Tells you how long the server has been running.
- **Unix Time** - Gives the current time as one big number: the seconds counted since January 1, 1970, the standard computers use.

### Loops & Functions

- **For Loop** - Repeats a section of your circuit a set number of times, counting as it goes.
- **For Loop Entry** - The starting point inside a For Loop, where each repeat pass begins.
- **For Each Array** - Repeats a section of your circuit once for every item in a list.
- **For Each Array Entry** - The starting point inside a For Each Array loop; each pass, it hands you the current item from the list.
- **For Each Map** - Repeats a section of your circuit once for every entry in a dictionary.
- **For Each Map Entry** - The starting point inside a For Each Map loop; each pass, it hands you the current entry.
- **Break** - Stops the loop it sits inside, jumping out early.
- **Function Definition** - The home of a custom function: a reusable mini-circuit you build once and then call from anywhere, instead of rebuilding the same thing over and over.
- **Function Entry** - The starting point inside a function, where running begins when the function is called.
- **Function Input** - A doorway that brings values into a function when it is called.
- **Function Call** - Runs one of your custom functions, handing it values and getting the results back.
- **Function Output** - The exit door of a function: it sends the function's results back to whatever called it.

### Math

- **Add** - Adds two numbers together. It can also add other kinds of values, like positions.
- **Subtract** - Takes the second number away from the first.
- **Multiply** - Multiplies two numbers together.
- **Divide** - Divides the first number by the second.
- **Negate** - Flips a number's sign: positive becomes negative, and negative becomes positive.
- **Modulo** - Gives the leftover after dividing one number by another. Handy for things that wrap around, like clock hands.
- **Modulo Floored** - Like Modulo, but the leftover always lands in the same range even when negative numbers are involved.
- **Pow** - Raises a number to a power, like squaring it (times itself) or cubing it.
- **Random** - Gives a random number somewhere between a lowest and highest value you set.

### Math - Rounding & Limits

- **Floor** - Rounds a number down to the whole number below it.
- **Ceil** - Rounds a number up to the whole number above it. Short for ceiling.
- **Round** - Rounds a number to the nearest whole number.
- **Abs** - The size of a number with its sign removed: how far it is from zero.
- **Sign** - Tells you whether a number is positive, negative, or zero.
- **Min** - Gives you the smaller of two numbers.
- **Max** - Gives you the bigger of two numbers.
- **Clamp** - Keeps a number inside a range you set, trimming anything that tries to go past either end.

### Math - Advanced

- **Sqrt** - The square root of a number: the value that, times itself, gives your number back.
- **e^x** - Raises the special number e (about 2.718) to the power you give. Used in growth and decay math.
- **Ln** - The natural logarithm of a number, the reverse of e^x.
- **Log** - The logarithm of a number, in a base you choose.
- **Blend** - Mixes between two values by an amount you set: 0 gives the first value, 1 gives the second, and anything in between gives a mix.
- **Remap** - Converts a number from one range into another. For example, turning a 0-to-1 value into a 0-to-100 value.
- **Easing** - Blends between two values following an easing curve, so the change speeds up or slows down gently instead of moving at one steady rate.

### Math - Trigonometry

Trigonometry is the math of angles and triangles. Most of these take an angle, or give one back.

- **Degrees To Radians** - Converts an angle measured in degrees into radians, the other common way of measuring angles.
- **Radians To Degrees** - Converts an angle measured in radians back into degrees.
- **Sin** - The sine of an angle, a wave-like value between -1 and 1.
- **Cos** - The cosine of an angle, a wave-like value between -1 and 1.
- **Tan** - The tangent of an angle.
- **Asin** - The reverse of Sin: give it a number, and it gives back the angle whose sine that is.
- **Acos** - The reverse of Cos: gives back the angle whose cosine is the number you give.
- **Atan** - The reverse of Tan: gives back the angle whose tangent is the number you give.
- **Atan2** - Gives the angle pointing toward a spot, from two values: how far over and how far up it is. Perfect for aiming things.
- **Sinh** - The hyperbolic sine of a number, a curve function that shows up in some physics and engineering formulas.
- **Cosh** - The hyperbolic cosine of a number, a curve function used in advanced math.
- **Tanh** - The hyperbolic tangent of a number, a curve function used in advanced math.
- **Asinh** - The reverse of Sinh.
- **Acosh** - The reverse of Cosh.
- **Atanh** - The reverse of Tanh.

### Math - Vectors

A vector is three numbers bundled together (called X, Y, and Z). Vectors usually stand for a position in the world, or a direction with a length.

- **Make Vector** - Builds a vector out of three separate numbers.
- **Split Vector** - Breaks a vector back into its three separate numbers.
- **Scale** - Stretches or shrinks a vector by a number you give, keeping its direction.
- **Magnitude** - The length of a vector: how big it is overall.
- **Magnitude Squared** - The length of a vector, squared. Builders use it as a faster stand-in when they only need to compare lengths.
- **Distance** - How far apart two points are.
- **Distance Squared** - The distance between two points, squared. A faster stand-in when you only need to compare distances.
- **Normalize** - Shrinks a vector down to length 1 while keeping its direction, giving you a pure direction with no size attached.
- **Dot Product** - A number that tells you how much two directions line up: pointing the same way gives a big number, at right angles gives zero, opposite ways gives a negative.
- **Cross Product** - Gives a new vector pointing at right angles to both of the two vectors you feed in.

### Math - Rotations

These work with rotations: which way something faces, and turning things around. A quaternion is a way of storing a rotation that turns very smoothly, without the flips and hiccups simpler angles can have.

- **Make Rotation** - Builds a rotation out of three angles: pitch (tilt up/down), yaw (turn left/right), and roll (lean sideways).
- **Split Rotation** - Breaks a rotation back into its three separate angles.
- **Make Quaternion** - Builds a quaternion rotation out of four numbers. What you see is all it has; this brick has no hidden extras.
- **Split Quaternion** - Breaks a quaternion back into its four separate numbers.
- **Angle Between Quaternions** - How far apart two rotations are, measured as an angle.
- **Direction to Quaternion** - Builds a rotation that faces along a direction you give.
- **Invert Quaternion** - Flips a rotation around, giving you the rotation that undoes it.
- **Quaternion Between Vectors** - The rotation that would turn one direction into another.
- **Quaternion Dot Product** - A number that tells you how similar two rotations are.
- **Quaternion from Axis and Angle** - Builds a rotation that spins around an axis you pick, by an angle you pick.
- **Quaternion Slerp** - Smoothly blends between two rotations, partway or all the way across. Its rotation inputs also hide individual number pins inside them, which you can reveal by shift-clicking the brick with the wire tool.
- **Quaternion to Axis and Angle** - Breaks a rotation down into the axis it spins around and how far it spins.
- **Quaternion to Direction** - Gives the direction a rotation is facing. Builders use it to push things in the direction they face.
- **Rotate Vector** - Turns a vector by a rotation, so it points the new way.

### Math - Colors

- **Make Color** - Builds a color out of red, green, and blue amounts, plus an optional see-through amount.
- **Split Color** - Breaks a color back into its red, green, blue, and see-through amounts.
- **Blend Colors** - Mixes two colors together by an amount you set.
- **Color to Hex** - Writes a color out as a hex code, the short text form used on web pages, like #FF8800.
- **Convert Color** - Converts a color from one format to another.
- **Make Color from Hex** - Builds a color from a hex code, like #FF8800.
- **Make Color from sRGB** - Builds a color from red, green, and blue numbers in the 0-to-255 range, the kind most color pickers show.
- **Split Color to sRGB** - Breaks a color into red, green, and blue numbers in the 0-to-255 range.

### Bitwise

These work on whole numbers at the level of bits: the tiny on/off switches computers store numbers as. Most beginners can skip this group until they need it.

- **NOT (Bitwise)** - Flips every bit inside a whole number: every on becomes off and every off becomes on.
- **AND (Bitwise)** - Combines two whole numbers bit by bit, keeping only the bits that are on in both.
- **OR (Bitwise)** - Combines two whole numbers bit by bit, keeping the bits that are on in either one.
- **XOR (Bitwise)** - Combines two whole numbers bit by bit, keeping the bits that are on in exactly one of them.
- **NAND (Bitwise)** - The bit-by-bit opposite of AND (Bitwise).
- **NOR (Bitwise)** - The bit-by-bit opposite of OR (Bitwise).
- **Bit Count** - Counts how many bits are switched on inside a whole number.
- **Shift Left (Bitwise)** - Slides all the bits in a whole number to the left, which multiplies the number by powers of two.
- **Shift Right (Arithmetic)** - Slides the bits to the right while keeping the number's sign, which roughly divides it by powers of two.
- **Shift Right (Logical)** - Slides the bits to the right and fills the empty spots with zeros.

## Wires - Data (72 bricks)

Storage and text: boxes that remember values, lists, dictionaries, working with words, changing values from one kind to another, and pointers to things in the game.

### Variables

- **Variable** - A named box that stores a value - a number, a piece of text, a yes/no answer, and more - so the rest of your circuit can use it later.
- **Set Variable** - Writes a new value into a Variable when it gets a trigger.
- **Increment Variable** - Adds an amount to the number stored in a Variable when it gets a trigger.
- **Get Variable** - Reads the value currently stored in a Variable.

### Arrays

An array is a list of values kept in order, like a row of numbered slots. These bricks build, change, search, and sort lists.

- **Array Variable** - A box that stores a whole list of values in order.
- **Clear Array** - Empties a list, removing every item in it.
- **Copy Array** - Makes a copy of a list, so you can change the copy without touching the original.
- **Fill Array** - Fills a list with copies of one value.
- **Resize Array** - Makes a list longer or shorter.
- **Get Array Element** - Reads the item at a position in a list, and tells you if that position was past the end of the list.
- **Set Array Element** - Writes a value into a position in a list.
- **Get Array Length** - Tells you how many items are in a list.
- **Find Array Element** - Searches a list for a value and tells you the position where it sits.
- **Insert Array Element** - Slips a new item into a list at a position you choose, shuffling the rest along to make room.
- **Remove Array Element** - Takes the item at a position out of a list.
- **Push to Array** - Adds an item to the end of a list.
- **Pop from Array** - Takes the last item off the end of a list and gives it to you.
- **Swap Array Elements** - Trades the positions of two items in a list.
- **Append Array** - Sticks one whole list onto the end of another.
- **Join Array** - Turns a list into a single piece of text, with an optional separator between the items, like commas.
- **Slice Array** - Copies a stretch of items out of one list into another, and tells you if you asked for more items than there are.
- **Reverse Array** - Flips a list back to front.
- **Shuffle Array** - Mixes a list into a random order.
- **Sort Array** - Puts a list in order, smallest to biggest.
- **Sort Arrays Together** - Sorts one list, and moves the matching items in other lists along with it, so rows of related information stay lined up.
- **Array Maximum** - The biggest value in a list.
- **Array Minimum** - The smallest value in a list.
- **Average Array** - The average of all the numbers in a list.
- **Sum Array** - All the numbers in a list added together into one total.

### Maps

A map is a dictionary: instead of numbered slots, you store values under names (called keys) and look them up by name later.

- **Map Variable** - A box that stores a dictionary of name-and-value pairs.
- **Clear Map** - Empties a dictionary, removing every entry.
- **Copy Map** - Makes a copy of a dictionary.
- **Get Map Element** - Looks up the value stored under a name in a dictionary.
- **Set Map Element** - Stores a value under a name in a dictionary.
- **Remove Map Element** - Removes the entry stored under a name.
- **Has Map Element** - Checks whether a dictionary has an entry under a name.
- **Get Map Keys** - Gives you a list of all the names stored in a dictionary.
- **Get Map Values** - Gives you a list of all the values stored in a dictionary.
- **Get Map Length** - Tells you how many entries are in a dictionary.

### Strings

A string is a piece of text, like a name or a message. These bricks build, search, and change text.

- **Append String** - Sticks one piece of text onto the end of another.
- **Format String** - Builds a piece of text from a template, filling in the blanks with values you give it. Handy for messages like "Player 1 scored 50 points".
- **Format Date as String** - Turns a date and time into a readable piece of text.
- **Get String Length** - Tells you how many characters are in a piece of text.
- **Find in String** - Finds where one piece of text appears inside another, and tells you the position.
- **String Contains** - Checks whether one piece of text appears anywhere inside another.
- **String Starts With** - Checks whether a piece of text begins with certain characters.
- **String Ends With** - Checks whether a piece of text ends with certain characters.
- **Get Substring** - Cuts a smaller piece out of a text, starting at a position you choose and going for a length you choose.
- **Replace in String** - Swaps one piece of text inside another for something else, everywhere it appears.
- **Split String** - Breaks a piece of text into a list, cutting wherever a separator you choose appears.
- **Trim String** - Removes spaces from the start and end of a piece of text.
- **String to Lower** - Converts a piece of text to all lowercase letters.
- **String to Upper** - Converts a piece of text to ALL UPPERCASE letters.
- **Codepoint to String** - Turns a character's number code into that character as text.
- **String to Codepoint** - Gives you the number code of a character in a piece of text.
- **String to Int** - Reads a whole number out of a piece of text, turning "42" into the number 42.
- **String to Number** - Reads a number, decimals included, out of a piece of text.

### Conversion

- **Convert** - Changes a value from one kind to another, for example turning a number into text.
- **Enum to Integer** - Turns a named choice - one option picked from a fixed list of options - into the number that stands for it.
- **Integer to Enum** - Turns a number back into the named choice it stands for.
- **Get Value Type** - Tells you what kind of value is travelling on a wire: a number, text, a yes/no answer, and so on.

### References

A reference is a pointer: it names one specific thing in the game so other bricks can use it.

- **Audio Reference** - Points to one specific sound, so other bricks can play it.
- **Brick Asset Reference** - Points to one specific brick design, so other bricks can use it.
- **Entity Type Reference** - Points to a kind of entity (the moving, living things in the world, like players and bots).
- **Font Reference** - Points to one specific text font, so other bricks can display text in it.
- **Get Pickup for Item** - Finds the pickup that matches an item: the version of the item that lies in the world waiting for a player to grab it.
- **Item Reference** - Points to one specific item, so other bricks can give it, show it, or check for it.
- **One Shot Audio Reference** - Points to one specific one-shot sound effect, so other bricks can play it.
- **Pickup Reference** - Points to one specific pickup: an item placed in the world for players to grab.
- **Projectile Reference** - Points to a kind of projectile: the things that cannons and weapons fire.
- **Weapon Resource Reference** - Points to one specific weapon resource, so other bricks can use it.
- **Wheel Engine Audio Reference** - Points to the set of sounds a vehicle engine makes.

## Wires - Gameplay (148 bricks)

These bricks connect your circuits to the game itself: things that happen in the world, players, teams, scores, health, movement, messages, and effects.

### Events

Events are starting points: each one fires a trigger when its moment happens, so the rest of your circuit can react.

- **Load Event** - Fires once when the build loads. Perfect for setting things up at the very start.
- **Round Start Event** - Fires when a round begins.
- **Round End Event** - Fires when a round ends.
- **Player Wins** - Fires when a player wins the round.
- **Team Wins** - Fires when a team wins the round.
- **Chat Command Event** - Fires when a player types a chat command that you choose.
- **Player Damaged Event** - Fires when a player takes damage.
- **Player Died Event** - Fires when a player dies.
- **Player Fired Weapon Event** - Fires when a player fires a weapon.
- **Player Joined Event** - Fires when a player joins the server.
- **Player Left Event** - Fires when a player leaves the server.
- **Player Joined Team Event** - Fires when a player joins a team.
- **Player Left Team Event** - Fires when a player leaves a team.
- **Player Spawned Event** - Fires when a player appears in the world.
- **Global Custom Event** - Listens for a custom signal, with a name you make up, that anyone in the game can send.
- **Send Global Custom Event** - Sends a custom signal that every Global Custom Event with the same name will hear.
- **Personal Custom Event** - Listens for a custom signal sent to one specific player.
- **Send Personal Custom Event** - Sends a custom signal to one specific player.

### Zones

Zones are invisible trigger areas made by the 2x2f Zone Projector brick (in Mechanics). These gates react when things enter or leave a zone, or tell you what is inside one.

- **Brick Changed in Zone Event** - Fires when a brick inside a zone is changed.
- **Brick Removed from Zone Event** - Fires when a brick is removed from inside a zone.
- **Entity Entered Zone Event** - Fires when an entity (a moving thing in the world) enters a zone.
- **Entity Left Zone Event** - Fires when an entity leaves a zone.
- **Get Entities in Zone** - Gives you a list of everything inside a zone right now.
- **Player Entered Zone Event** - Fires when a player steps into a zone.
- **Player Left Zone Event** - Fires when a player leaves a zone.
- **Get Players in Zone** - Gives you a list of the players inside a zone right now.
- **Projectile Entered Zone Event** - Fires when a projectile flies into a zone.
- **Projectile Left Zone Event** - Fires when a projectile leaves a zone.

### Players

- **Get Player (Temporary)** - Gets hold of a player for quick, short-term use, for example the player who just triggered something.
- **Get Player (Persisted)** - Gets hold of a player in a way that stays saved, so it still works later, even across sessions.
- **Find Player by Name** - Looks up a player by their name.
- **Fill Array from Players** - Fills a list with every player in the game.
- **Get User Display Name** - A player's display name: the name shown in the game.
- **Get User Name** - A player's account username.
- **Get User Id** - A player's unique account ID number.
- **Has Permission** - Checks whether a player has a given permission on the server.
- **Has Role** - Checks whether a player has a given role.
- **Is Trusted By Brick Owner** - Checks whether the owner of a brick trusts a player, meaning the player is allowed to interact with that owner's things.
- **Set Character Team Permission** - Sets a team-related permission for a player's character.
- **Get Aim** - Tells you where a player is aiming.
- **Get Inputs** - Takes a one-time snapshot of the keys and buttons a player is pressing right now.
- **Get Player Scale** - Tells you how big a player's character is.
- **Set Player Scale** - Changes how big a player's character is.
- **Force Respawn Player** - Makes a player respawn right away.
- **Set Can Respawn** - Chooses whether a player is allowed to respawn.

### Teams & Scores

- **Fill Array from Team Members** - Fills a list with every member of a team.
- **Get Player Team** - Tells you which team a player is on.
- **Get Team By Name** - Looks up a team by its name.
- **Get Team Name** - Tells you the name of a team.
- **Is Builder Team** - Checks whether a team is the builder team.
- **Is Unaffiliated Team** - Checks whether a team is the unaffiliated team: the "no team" team.
- **Set Player Team** - Puts a player onto a team.
- **Set Player Team Pinned** - Sets whether a player's team assignment is pinned, so it stays put.
- **Get Current Round** - Tells you the current round the game is on.
- **Get Leaderboard Value** - Reads a player's score from a leaderboard.
- **Set Leaderboard Value** - Sets a player's score on a leaderboard.
- **Increment Leaderboard Value** - Adds to a player's score on a leaderboard.
- **Get Team Leaderboard Value** - Reads a team's score from a leaderboard.
- **Set Team Leaderboard Value** - Sets a team's score on a leaderboard.
- **Increment Team Leaderboard Value** - Adds to a team's score on a leaderboard.

### Inventory

- **Add Character Inventory Brick** - Gives a player a brick in their inventory.
- **Add Character Inventory Entity** - Adds an entity to a player's inventory.
- **Add Character Inventory Entry** - Adds an entry to a player's inventory.
- **Add Character Inventory Item** - Gives a player an item in their inventory.
- **Add Character Inventory Item (Advanced)** - Gives a player an item in their inventory, with extra options.
- **Get Character Inventory Entry** - Reads an entry from a player's inventory.
- **Get Current Inventory Slot** - Tells you which inventory slot a player currently has selected.
- **Set Character Inventory Brick** - Sets a brick into a slot of a player's inventory.
- **Set Character Inventory Entity** - Sets an entity into a slot of a player's inventory.
- **Set Character Inventory Entry** - Sets an entry into a slot of a player's inventory.
- **Set Character Inventory Item** - Sets an item into a slot of a player's inventory.
- **Set Character Inventory Item (Advanced)** - Sets an item into a slot of a player's inventory, with extra options.

### Health & Ammo

- **Get Player Damage** - Reads a player's damage value.
- **Set Player Damage** - Sets a player's damage value.
- **Inc Player Damage** - Adds to a player's damage value.
- **Get Player Ammo** - Tells you how much ammo a player has.
- **Set Player Ammo** - Sets how much ammo a player has.
- **Grant Player Ammo** - Gives a player more ammo.
- **Get Weapon Chamber Ammo** - Tells you how much ammo is loaded in the chamber of a player's weapon.
- **Set Weapon Chamber Ammo** - Sets the ammo loaded in a weapon's chamber.
- **Inc Weapon Chamber Ammo** - Adds to the ammo loaded in a weapon's chamber.

### Entity Movement

An entity is any moving thing in the world: a player, a bot, a vehicle, a spawned object. These bricks move entities around and read how they are moving. Speeds and pushes here use the world's fixed directions, not the direction the entity happens to face.

- **Get Location of Entity** - Tells you where a thing is in the world.
- **Set Location of Entity** - Moves a thing to a position you give.
- **Get Rotation of Entity** - Tells you which way a thing is facing.
- **Set Rotation of Entity** - Turns a thing to face a rotation you give.
- **Get Location and Rotation of Entity** - Tells you where a thing is and which way it faces, in one go.
- **Set Location and Rotation of Entity** - Moves and turns a thing in one go.
- **Get Own Location and Rotation** - Tells you where the brick running this circuit is, and which way it faces.
- **Add Location and Rotation to Entity** - Nudges a thing by adding an offset to where it is and how it is turned.
- **Teleport Entity** - Instantly moves a thing somewhere else.
- **Relative Teleport Entity** - Teleports a thing by an offset from where it is right now.
- **Entity Teleport Point** - A destination point used when teleporting entities.
- **Get Velocity of Entity** - Tells you how fast a thing is moving, and in which direction.
- **Set Velocity of Entity** - Sets how fast a thing moves, and in which direction.
- **Add Velocity to Entity** - Adds a push to a thing's movement.
- **Get Linear Velocity of Entity** - Tells you how fast a thing is moving in a straight line, not counting any spin.
- **Set Linear Velocity of Entity** - Sets a thing's straight-line speed and direction, not counting spin.
- **Get Angular Velocity of Entity** - Tells you how fast a thing is spinning.
- **Set Angular Velocity of Entity** - Sets how fast a thing spins.
- **Get Speed of Entity** - Tells you how fast a thing is moving, as a single number.
- **Get Velocity of Entity at Point** - Tells you how fast one specific point on a thing is moving. Handy for spinning things, where different points move at different speeds.
- **Set Gravity Direction of Entity** - Changes which way gravity pulls on a thing.
- **Is Frozen** - Checks whether a thing is frozen in place.
- **Set Entity Frozen** - Freezes a thing in place, or unfreezes it.
- **Set Entity Visible** - Shows or hides a thing.
- **Set Entity Visible To** - Shows or hides a thing for one specific player, while everyone else sees it normally.

### Entities

- **Copy Entity Custom Properties** - Copies all of one thing's custom saved values onto another thing.
- **Get Entity Custom Property** - Reads a custom value stored on a thing, under a name you chose.
- **Remove Entity Custom Property** - Deletes a custom value stored on a thing.
- **Set Entity Custom Property** - Stores a custom value on a thing under a name you choose, so you can read it back later. A great way to give things a memory.
- **Get Entity Tag** - Reads the tag (a label) attached to a thing.
- **Set Entity Tag** - Sets the tag (a label) on a thing.

### World

- **Spawn Prefab** - Brings a saved build (a prefab) into the world.
- **Destroy Spawned Prefab** - Removes a prefab that was spawned into the world.
- **Destroy Spawned Entity** - Removes a thing that was spawned into the world.
- **Get Entity Team** - Tells you which team a thing belongs to.
- **Set Entity Team** - Puts a thing onto a team.
- **Get Environment Property** - Reads a setting of the world itself, like the time of day.
- **Set Environment Property** - Changes a setting of the world itself, like the time of day.
- **Read Brick Grid** - Gives you the whole build (called a grid) that a brick belongs to. For example, put it on a vehicle and it hands you the vehicle itself, so your wires can work with the whole thing.
- **Whole Grid Interaction** - Fires when a player interacts with a whole build at once, rather than one single brick.
- **Whole Grid Targeted Event** - Fires when a player targets a whole build at once.
- **Sweep/Raycast** - Shines an invisible beam from a point, in a direction you choose, and reports what it hits. Like a laser pointer that can tell you what it is pointing at.
- **Sweep/Raycast (Advanced)** - The same beam check with full control: you pick what it can hit (bricks, players, the ground and map), how thick the beam is, and what it should ignore. It has separate signals for hit and miss, and besides the hit spot and distance it also reports what it hit and that thing's color.

### Bricks & Components

- **Get Brick Property** - Reads one of a brick's built-in settings, like whether it is visible or whether things can bump into it.
- **Set Brick Property** - Changes one of a brick's built-in settings.
- **Add Component** - Adds a component (an extra feature pack, listed in the Components section below) to a brick.
- **Get Component** - Gets hold of a component attached to a brick, so you can work with it.
- **Remove Component** - Removes a component from a brick.
- **Get Component Property** - Reads a setting of a component on a brick.
- **Set Component Property** - Changes a setting of a component on a brick.

### Messages

- **Broadcast Chat Message** - Sends a chat message to everyone in the game.
- **Show Chat Message** - Shows a chat message to one player.
- **Broadcast Status Message** - Shows a status message to everyone in the game.
- **Show Status Message** - Shows a status message to one player.
- **Show Hint** - Shows a short hint message to a player.
- **Print to Console** - Writes text to the console. Mostly used while building, to check that your circuit is doing what you expect.
- **Display Text** - Shows text on a player's screen as part of the display.
- **Show Message Box** - Pops up a message box for a player, with an OK button.
- **Show OK/Cancel Box** - Pops up a box with OK and Cancel buttons, and tells you which one the player picked.
- **Show Yes/No Box** - Pops up a box with Yes and No buttons, and tells you which one the player picked.
- **Show Text Input Box** - Pops up a box where a player can type something, and gives you what they typed.

### Effects

- **One Shot Audio** - Plays a sound effect once.
- **Play Audio at Entity** - Plays a sound at a thing's location, so it sounds like it is coming from there.
- **Play Client Audio** - Plays a sound for one specific player only.
- **Play Global Audio** - Plays a sound for everyone in the game.
- **Spawn Explosion** - Sets off an explosion.
- **Spawn Explosion At** - Sets off an explosion at a position you choose.

## Components (27 add-ons)

Components are not bricks you place on their own. They are add-ons you attach to a brick, and each one gives that brick the features of the matching full-size brick or device. Any brick can become a seat, a thruster, a light, and more, just by adding the right component.

### Environment

- **Audio** - Adds sound to a brick, so it can play audio out into the world.
- **Point Light** - Adds a light that glows in every direction from the brick.
- **Spotlight** - Adds a focused beam of light, like a flashlight or a stage light.
- **One Shot Audio Player** - Adds a player for one-off sound effects to a brick.
- **Text Decal** - Adds text displayed on the brick, like a sign or a label.

### Gameplay

- **Bot Spawn** - Makes the brick a place where bots appear.
- **Checkpoint** - Makes the brick a checkpoint that records a player's progress.
- **Damage** - Makes the brick hurt players who touch it.
- **Goal Point** - Makes the brick a goal: reaching it finishes the course.
- **Directional Aerodynamic Surface** - Adds a wing surface that makes lift in one chosen direction, for steering flying builds.
- **Attached Zone** - Adds a trigger area that is attached to the brick and moves along with it.
- **Item Spawn** - Makes the brick spawn an item that players can pick up.
- **Prefab Spawn** - Makes the brick able to bring a saved build (a prefab) into the world.
- **Projectile Spawner** - Makes the brick shoot projectiles.
- **Spawn Point** - Makes the brick a place where players appear.

### Utility

- **Brick Property Changer** - Adds controls for changing the brick's own built-in settings through wires.
- **Seat** - Turns any brick into a seat that a player can sit in and control things from.
- **Gyroscope** - Adds a gyroscope stabilizer to a brick, helping keep builds and vehicles level.
- **Teleport Destination** - Marks the brick as a place that things can be teleported to.
- **Thruster** - Adds a thruster to a brick, with settings for its force and throttle, so the brick can push itself and whatever it is attached to.
- **Weight** - Adds adjustable weight to a brick, for balancing builds and vehicles.
- **Read Brick** - Lets a circuit read information from the brick it is attached to.

### Interactive

- **Button** - Turns any brick into a button that players can press.
- **Interactable** - Makes a brick something players can click or use.
- **Switch** - Turns any brick into an on/off switch.
- **Target** - Makes a brick react when it is hit, like a shooting target.
- **Touch** - Makes a brick react when a player touches it.

Every brick in the in-game catalog is listed here: 455 bricks, plus the 27 attachable components. Happy building.
