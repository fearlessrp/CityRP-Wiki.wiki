## General Notes ##

* Tabs should be used in code rather than spaces. This allows for easier navigation of code.
* Semi-colons are not required at the EOL in Lua, and therefore should not be used.
* LF should be used for end of file. This can be set in your text editor.
* Non-overwriting variable names should be used in functions (ply instead of player, for example).
* Serverside files must be prefixed with sv_
* Shared files must be prefixed with sh_
* Clientside files must be prefixed with cl_

## Commenting ##

Comments should use -- ... and --[[...]]-- with whitespace.

```lua
-- Do this
--[[ Do this for multiple lines
Of text ]]--

// Don't do this
--Or this
```

## Variable Naming ##

Camelcase should be the standard used when naming variables.

```lua
-- Do this
local totalAmount = 0

-- Don't do this
local total_amount = 0
```

## Statements ##

### Parentheses ###

Statements should be wrapped in parentheses with no spaces before text

```lua
-- Do this
if (money >= 500) then
    ...
end

-- Don't do this
if money >= 500 then
    ...
end

-- Or this
if ( money >= 500 ) then
    ...
end
```

### Padding ###
No line padding is required after the statement or before the end.

```lua
-- Do this
if (x) then
    ...
end

-- Don't do this
if (x) then

    ...

end
```

### Operators ###

Use && and || for and + or, with a space between operators.

```lua
-- Do this
if (x && y) then
    ...
end

-- Don't do this
if (x and y) then
    ...
end
```

## Use of quotation marks ##

Double quotes should be used when defining a string. When needed in a string, either escape double quotes or use single quotes dependent on the situation.

```lua
-- Do this
local name = "Conn's House"
-- or
local nick = "\"Player123\""

-- Don't do this
local name = 'Conn'
```

## Network Vars ##

NW2Vars should be used in place of NWVars. These lack any documentation on the Garry's Mod Wiki, however they have the same syntax as NWVars with much better performance.

```lua
-- Do this
Entity:SetNW2Int("Money", 5000)
local money = Entity:GetNW2Int("Money", 0)
-- Don't do this
Entity:SetNWInt("Money", 5000)
local money = Entity:GetNWInt("Money", 0)
```