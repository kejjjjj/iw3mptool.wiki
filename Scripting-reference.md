Learn the language first: https://varjus.org

See script examples compatible with this project: https://github.com/kejjjjj/iw3mptool/tree/master/__varjus_examples

usage: varjus_exec <script located in cod4root/varjus>

## Global scope functions

> ```js
> printlnbold(text) - print at the middle of the screen
> println(text) - print to obituary
> send_command(text) - send console command
> sleep(duration_in_ms) - pause execution
> get_dvar_int(dvar_name)
> get_dvar_float(dvar_name)
> get_dvar_string(dvar_name)
> ```

## Static objects
> ```js
> self
> global
> level
> world
> ```
## self

> ### methods
> ```js
> set_angles(x, y, z) - set player angles
> look_at(x, y, z) - make the player look at this coordinate
> angles_to_forward() - returns the angles to forward
> ```

> ### properties

> ```js
> angles
> origin
> velocity
> view_origin
> view_height
> pm_flags
> pm_time
> gravity
> speed
> id
> ```

## global

> ### properties
> ```js
> game_directory (returns the root directory of the game)
> ```

## level

> ### properties
> ```js
> players  - returns an array of player objects, print the object to see its properties
> entities - returns an array of entity objects, print the object to see its properties
> ```
## world

> ### methods
> ```js
> trace(mins, maxs, start, end, mask) - returns trace results
> player_trace(mins, maxs, start, end) - returns trace results
> debug_string(origin, color, scale, text, duration)
> debug_line(start, end, color, depthtest, duration)
> ```
> ### properties

> ```js
> brushes - returns an array of brush objects, print the object to see its properties
> terrain - returns an array of terrain objects, print the object to see its properties
> models  - returns an array of model objects, print the object to see its properties
> name    - returns the name of the d3dbsp
> ```
