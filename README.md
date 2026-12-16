# Roblox Luau Style Guide

This guide sets the coding conventions for Roblox Luau in this project: scripts,
LocalScripts and ModuleScripts that run in Roblox experiences. It started as a
fork of the [LuaRocks Lua style guide](https://github.com/luarocks/lua-style-guide)
and keeps its structure and much of its reasoning. Where Roblox practice is
different, Roblox practice wins.

Two tools enforce most of these rules, so you don't have to check them by hand:

* [StyLua](https://github.com/JohnnyMorganz/StyLua) formats code.
* [Selene](https://github.com/Kampfkarren/selene) lints it, using the `roblox`
standard library.

When this guide and the formatter disagree, the formatter's output is correct
and this guide should be fixed.

> **Draft choice:** Lines marked like this are choices made for the first
draft. Confirm or change them, then delete the marker.

Other sources this guide borrows from:

* https://roblox.github.io/lua-style-guide/
* https://luau.org/
* https://github.com/Olivine-Labs/lua-style-guide/
* http://lua-users.org/wiki/LuaStyleGuide

## Contents

* [Indentation and formatting](#indentation-and-formatting)
* [Naming](#naming)
* [Services](#services)
* [Requiring modules](#requiring-modules)
* [Type annotations](#type-annotations)
* [Documentation](#documentation)
* [Tables](#tables)
* [Strings](#strings)
* [Functions](#functions)
* [Variables](#variables)
* [Conditional expressions](#conditional-expressions)
* [Blocks](#blocks)
* [Spacing](#spacing)
* [Client and server](#client-and-server)
* [Events and cleanup](#events-and-cleanup)
* [Yielding and the task library](#yielding-and-the-task-library)
* [Errors](#errors)
* [Modules](#modules)
* [Classes](#classes)
* [File structure](#file-structure)
* [Static checking](#static-checking)

## Indentation and formatting

* Indent with tabs, one tab per level. Do not mix tabs and spaces for
indentation.

```lua
for _, player in Players:GetPlayers() do
	for itemName, count in inventories[player] do
		if count > 0 then
			print(itemName)
		end
	end
end
```

> **Rationale:** Tabs are the Roblox Studio script editor default and StyLua's
default, so code written in Studio and code formatted by StyLua look the same.
Each reader can choose how wide a tab looks.

> **Draft choice:** Tabs, displayed as 4 columns. Some Roblox teams use 4
spaces instead. Either works if StyLua enforces it.

* Keep lines to 120 columns or fewer. StyLua wraps longer lines for you. If a
wrapped line is still hard to read, split the expression into named local
variables.

> **Draft choice:** 120 columns, which is StyLua's default.

* Use LF (Unix) line endings.

* Run StyLua before committing. Do not hand-format around it.

## Naming

* Use the case that matches what a name refers to:

| Kind | Case | Example |
| --- | --- | --- |
| Local variables and parameters | `camelCase` | `local playerCount = 0` |
| Functions and methods | `camelCase` | `local function getHealth()`, `function Weapon:fire()` |
| Services | `PascalCase`, same as the service name | `local Players = game:GetService("Players")` |
| Classes | `PascalCase` | `local Weapon = {}` |
| Required modules | `PascalCase`, same as the ModuleScript | `local Inventory = require(...)` |
| Types | `PascalCase` | `export type ItemData = { ... }` |
| Constants | `SCREAMING_SNAKE_CASE` | `local MAX_HEALTH = 100` |
| Private fields and methods | leading `_` then `camelCase` | `self._connections` |
| Instances you create or find | `camelCase` local, `PascalCase` `Name` | `local spawnPart = workspace.SpawnPart` |

> **Rationale:** Roblox's own API uses `PascalCase` for services, classes,
properties and methods. Using `camelCase` for your own locals and functions
makes it clear at a glance which names are yours and which come from the
engine.

> **Draft choice:** `camelCase` for methods on your own classes. Roblox's
built-in methods are `PascalCase` (`part:Destroy()`), and some teams match
that. Pick one and keep it.

```lua
-- bad
local players = game:GetService("Players")
local Player_Count = 0
local function GetHealth() end
local maxhealth = 100

-- good
local Players = game:GetService("Players")
local playerCount = 0
local function getHealth() end
local MAX_HEALTH = 100
```

* Acronyms only capitalize the first letter: `HttpService`, `jsonData`,
`UiController`, not `JSONData` or `UIController`. This matches most Roblox
names, such as `HttpService`. Engine names that break the rule, such as
`UIListLayout`, keep their own spelling.

* Prefer `is`, `has`, `can` or `should` for booleans and for functions that
return booleans:

```lua
-- bad
local function alive(humanoid: Humanoid): boolean
	return humanoid.Health > 0
end

-- good
local function isAlive(humanoid: Humanoid): boolean
	return humanoid.Health > 0
end
```

* Variable names with larger scope should be more descriptive than those with
smaller scope. Avoid one-letter names except for very small scopes (under ten
lines) or loop counters.

* `i` should be used only as a counter in numeric `for` loops or when iterating
an array.

* Prefer descriptive names over `k` and `v` when iterating, unless the function
works on any table.

* Use `_` for values you ignore:

```lua
for _, item in items do
	giveItem(player, item)
end
```

* Give instances you create a `Name`, so they are easy to find in the Explorer:

```lua
local folder = Instance.new("Folder")
folder.Name = "Projectiles"
folder.Parent = workspace
```

* Do not use names that start with `_` followed by an uppercase letter (such as
`_G` or `_VERSION`). Luau reserves them.

## Services

* Get every service with `game:GetService()` at the top of the script, one per
line, in alphabetical order. Name the local exactly like the service.

```lua
-- bad
local players = game.Players
local rs = game:GetService("ReplicatedStorage")

-- good
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
```

> **Rationale:** `GetService` works even if a service has been renamed or has
not been created yet, while `game.ServiceName` can fail. Keeping services at the
top shows at a glance what a script depends on.

* Use the `workspace` global, not `game:GetService("Workspace")` or
`game.Workspace`.

* Do not call `GetService` inside functions or loops. Use the local you got at
the top.

* Order the top of every script like this, with a blank line between groups:
  1. `--!strict` and other directives
  2. Services
  3. Required modules
  4. Constants
  5. Module-level variables
  6. Functions
  7. Event connections and the code that runs on start
  8. `return` (ModuleScripts only)

## Requiring modules

* Require modules by their instance path, starting from a service local or
`script`. Do not require by asset ID or by string.

```lua
-- bad
local Inventory = require("Inventory")
local Inventory = require(game.ReplicatedStorage.Shared.Inventory)
local Inventory = require(1234567890)

-- good
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Inventory = require(ReplicatedStorage.Shared.Inventory)
```

* On the client, wait for replicated instances before you use them. Use
`WaitForChild` on the top-level folder; the children of a ModuleScript's
ancestors replicate with it.

```lua
-- LocalScript
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Shared = ReplicatedStorage:WaitForChild("Shared")
local Inventory = require(Shared.Inventory)
```

> **Draft choice:** `WaitForChild` only on the top-level folder, not on every
level of the path. This is safe when the folder's contents ship with it, which
is true for anything placed in Studio or synced by Rojo.

* Use `script.Parent` only for modules in the same package as the current
script, and never more than two levels up. Past that, start from a service.

```lua
-- good
local Signal = require(script.Parent.Signal)
```

* Name the local after the ModuleScript, and do not rename modules:

```lua
-- bad
local inv = require(ReplicatedStorage.Shared.Inventory)

-- good
local Inventory = require(ReplicatedStorage.Shared.Inventory)
```

> **Rationale:** Code is easier to read if you don't have to scroll to the top
to check what a module was called.

* Always call `require` with parentheses: it is a function call.

## Type annotations

* Start every script with `--!strict`.

```lua
--!strict
local Players = game:GetService("Players")
```

> **Rationale:** Strict mode catches typos, `nil` access and wrong argument
types in Studio's Script Analysis before the game runs.

> **Draft choice:** `--!strict` everywhere. If a script can't pass strict mode,
it may use `--!nonstrict` with a comment saying why, but never `--!nocheck`.

* Annotate the type of every parameter and the return type of every function a
module exposes. Annotate local functions too, unless they are short callbacks.

```lua
-- bad
function Inventory.addItem(player, itemName, count)
	-- ...
end

-- good
function Inventory.addItem(player: Player, itemName: string, count: number): boolean
	-- ...
end
```

* Let Luau infer the types of local variables. Annotate a local only when
inference gets it wrong, or when it starts as `nil` or an empty table.

```lua
local health = 100 -- inferred as number
local target: Model? = nil
local scores: { [Player]: number } = {}
```

* Use `?` for values that can be `nil`, and check them before use.

```lua
local function getCharacterRoot(player: Player): BasePart?
	local character = player.Character
	if not character then
		return nil
	end

	return character:FindFirstChild("HumanoidRootPart") :: BasePart?
end
```

* Name types in `PascalCase`. Export types other scripts need with
`export type`, and declare them near the top of the module, after the requires.

```lua
export type ItemData = {
	name: string,
	price: number,
	isStackable: boolean,
}
```

* Use `::` casts sparingly, and only when you know more than the type checker,
such as after `FindFirstChild` or `WaitForChild`. Do not cast to `any` to
silence an error.

* Prefer type annotations over runtime `assert(typeof(x) == "...")` checks for
calls between your own scripts. Do check types at runtime on anything that
comes from a client; see [Client and server](#client-and-server).

## Documentation

* Write a comment above each public function that says _what_ it does and
anything a caller must know. Types already document the parameters, so do not
repeat them.

```lua
-- Adds `count` of an item to the player's inventory.
-- Returns false if the inventory is full.
function Inventory.addItem(player: Player, itemName: string, count: number): boolean
	-- ...
end
```

> **Draft choice:** Plain `--` comments. Teams that publish documentation sites
often use [Moonwave](https://eryn.io/moonwave/) `--[=[ ]=]` blocks instead.

* Prefer comments that explain _what_ and _why_ over comments inside a function
that explain _how_. If a function needs many inside comments, split it into
smaller functions with descriptive names.

* Use `TODO` for missing work and `FIXME` for known problems in existing code.

```lua
-- TODO: save inventory to DataStore
local function onPlayerRemoving(player: Player)
	-- FIXME: runs twice if the server shuts down
end
```

## Tables

* When creating a table, fill in its fields all at once if you can:

```lua
local itemData = {
	name = "Sword",
	damage = 25,
}
```

* Put a trailing comma after the last field of a multi-line table.

> **Rationale:** It makes adding a field a one-line change and keeps diffs short.

* Use plain `key` syntax whenever possible. Use `["key"]` only for keys that
are not valid identifiers, and don't mix the two in one table:

```lua
local headers = {
	["Content-Type"] = "application/json",
	["X-Request-Id"] = requestId,
}
```

* Use dot notation for known fields and `[]` for keys held in a variable:

```lua
-- bad
local damage = itemData["damage"]

-- good
local damage = itemData.damage
local count = inventory[itemName]
```

* Iterate tables with generalized iteration (`for key, value in tbl do`). Use
`ipairs` or `pairs` only when you need to make the order or the stopping rule
explicit.

> **Draft choice:** Generalized iteration by default. It is the current Luau
recommendation, but some older codebases always spell out `ipairs` or `pairs`.

* Use `table.insert`, `table.remove`, `table.clear`, `table.find` and
`table.freeze` instead of writing your own loops.

## Strings

* Use `"double quotes"`. Use `'single quotes'` only to avoid escaping double
quotes inside the string.

```lua
local itemName = "Sword"
local message = 'They said "hello"'
```

* Use string interpolation instead of long concatenations:

```lua
-- bad
local message = "Welcome, " .. player.Name .. "! You have " .. coins .. " coins."

-- good
local message = `Welcome, {player.Name}! You have {coins} coins.`
```

## Functions

* Use function declaration syntax for named functions. Keep `local function`
for functions used only in this script.

```lua
-- bad
local onTouched = function(hit: BasePart)
	-- ...
end

-- good
local function onTouched(hit: BasePart)
	-- ...
end
```

* Validate early and return as early as possible:

```lua
-- bad
local function isValidName(name: string): boolean
	local isValid = #name > 3
	isValid = isValid and #name < 30

	-- ...stuff...

	return isValid
end

-- good
local function isValidName(name: string): boolean
	if #name < 3 or #name > 30 then
		return false
	end

	-- ...stuff...

	return true
end
```

* Always use parentheses on calls, even with a single string or table argument:

```lua
-- bad
local Players = game:GetService "Players"
local weapon = Weapon.new { damage = 10 }

-- good
local Players = game:GetService("Players")
local weapon = Weapon.new({ damage = 10 })
```

> **Rationale:** Without parentheses it is not obvious what the precedence is,
and StyLua adds them anyway.

* Use method syntax (`:`) to call methods:

```lua
-- bad
part.Destroy(part)

-- good
part:Destroy()
```

## Variables

* Always use `local`. Never create globals, and do not use `_G` or `shared` to
pass data between scripts; use a ModuleScript instead.

```lua
-- bad
coins = 0
_G.coins = 0

-- good
local coins = 0
```

> **Rationale:** Globals are hard to trace and can be changed from anywhere. A
local stays in one script, so you can see everything that uses it.

* Declare variables in the smallest scope possible, close to where they are
used.

```lua
-- bad
local function getDisplayName(player: Player): string?
	local name = player.DisplayName

	loadProfile(player)
	print("loading...")

	-- ...other stuff...

	if name == "" then
		return nil
	end

	return name
end

-- good
local function getDisplayName(player: Player): string?
	loadProfile(player)
	print("loading...")

	-- ...other stuff...

	local name = player.DisplayName

	if name == "" then
		return nil
	end

	return name
end
```

> **Rationale:** Luau has lexical scoping. Declaring a variable later gives it a
smaller scope, so it's easier to check everything that can affect it.

* Avoid shadowing a variable from an outer scope with the same name.

## Conditional expressions

* `false` and `nil` are falsy. Use the shortcut unless you need to tell `false`
and `nil` apart:

```lua
-- bad
if character ~= nil then
	-- ...
end

-- good
if character then
	-- ...
end
```

* Avoid designing APIs that depend on the difference between `nil` and `false`.

* Use `if`-expressions instead of the `and`/`or` trick when choosing between
two values:

```lua
-- bad
local label = isVip and "VIP" or "Player"

-- good
local label = if isVip then "VIP" else "Player"
```

> **Rationale:** `x and y or z` returns `z` when `y` is `false` or `nil`, which
is a common bug. Luau's `if`-expression has no such trap.

* `or` for a default value is fine: `local speed = options.speed or 16`.

## Blocks

* Always put the body of a block on its own lines, even for `return` or `break`:

```lua
-- bad
if not character then return end

-- good
if not character then
	return
end
```

> **Draft choice:** No single-line blocks, because StyLua's default expands
them. If you prefer one-liners for guard clauses, set
`collapse_simple_statement` in `stylua.toml`.

* Use `continue` to skip to the next loop iteration instead of wrapping the
whole body in an `if`:

```lua
for _, player in Players:GetPlayers() do
	if not player.Character then
		continue
	end

	-- ...
end
```

* One statement per line. Do not use semicolons.

## Spacing

StyLua handles spacing. For reference, the rules it applies are:

* A space after `--`.
* A space after commas, and around operators (including `..`) and `=`.
* Spaces inside braces of single-line tables: `{ 1, 2, 3 }`.
* No space between a function name and its `(`.
* Multi-line tables and function bodies indented from the start of the line,
not aligned to the opening construct:

```lua
-- bad
local spawnPoints = { workspace.SpawnA,
                      workspace.SpawnB }

-- good
local spawnPoints = {
	workspace.SpawnA,
	workspace.SpawnB,
}
```

* One blank line between functions and between the groups at the top of a
script.

* Do not align `=` signs across lines.

```lua
-- bad
local health      = 100
local walkSpeed   = 16

-- good
local health = 100
local walkSpeed = 16
```

> **Rationale:** Aligning adds noise to diffs every time a longer name is added.

## Client and server

* Put code where it runs:

| Code | Script type | Location |
| --- | --- | --- |
| Server only | `Script` | `ServerScriptService` |
| Server-only modules and assets | `ModuleScript` | `ServerStorage` |
| Client only | `LocalScript` | `StarterPlayer.StarterPlayerScripts` (or `StarterCharacterScripts` if it must reset with the character) |
| Shared by server and client | `ModuleScript` | `ReplicatedStorage` |
| Remotes | `RemoteEvent`, `RemoteFunction` | A `Remotes` folder in `ReplicatedStorage` |

* Never put secrets, server logic or anything clients should not read in
`ReplicatedStorage` or `Workspace`. Clients can read everything that
replicates.

* Never trust the client. Every handler for a `RemoteEvent` or
`RemoteFunction` on the server must check the types and values of its
arguments, and check that the player is allowed to do what they ask.

```lua
-- bad
buyItemRemote.OnServerEvent:Connect(function(player, itemName, price)
	removeCoins(player, price)
	giveItem(player, itemName)
end)

-- good
buyItemRemote.OnServerEvent:Connect(function(player: Player, itemName: unknown)
	if typeof(itemName) ~= "string" then
		return
	end

	local item = ItemCatalog[itemName]
	if not item or getCoins(player) < item.price then
		return
	end

	removeCoins(player, item.price)
	giveItem(player, itemName)
end)
```

> **Rationale:** Exploiters can fire any remote with any arguments. The server
must decide prices, damage and results itself.

* Type remote arguments received on the server as `unknown` and narrow them
with `typeof` before use.

* Avoid `RemoteFunction:InvokeClient()`. If the client errors or never answers,
the server thread hangs or errors. Use a `RemoteEvent` and let the client fire
back.

* Use `RunService:IsServer()` or `RunService:IsClient()` only in shared modules
that truly must behave differently on each side. Prefer separate modules.

## Events and cleanup

* Keep every connection you make to something that outlives the current object,
and disconnect it when you're done.

```lua
-- bad
function Weapon.new(tool: Tool)
	local self = setmetatable({}, Weapon)
	tool.Activated:Connect(function()
		self:fire()
	end)
	return self
end

-- good
function Weapon.new(tool: Tool)
	local self = setmetatable({}, Weapon)
	self._connections = {}

	table.insert(
		self._connections,
		tool.Activated:Connect(function()
			self:fire()
		end)
	)

	return self
end

function Weapon.destroy(self: Weapon)
	for _, connection in self._connections do
		connection:Disconnect()
	end
	table.clear(self._connections)
end
```

> **Rationale:** A connection keeps its function, and everything the function
refers to, alive. Forgotten connections are the most common memory leak in
Roblox games.

* Give every class that connects to events or creates instances a `destroy`
method that cleans up all of it.

> **Draft choice:** A plain table of connections, as shown. For bigger projects
a cleanup library such as [Trove](https://sleitnick.github.io/RbxUtil/api/Trove/)
or [Janitor](https://howmanysmall.github.io/Janitor/) is fine; pick one and use
it everywhere.

* Calling `Destroy()` on an instance disconnects the connections to that
instance's own events, so you don't need to track those separately. You do
need to track connections to anything else, such as `Players`, `RunService`,
other instances or your own signals.

* Clean up per-player data when the player leaves:

```lua
local playerData: { [Player]: PlayerData } = {}

Players.PlayerRemoving:Connect(function(player: Player)
	playerData[player] = nil
end)
```

* Use `Once` for connections that only need to fire one time.

* Handle players who joined before your `PlayerAdded` connection was made:

```lua
Players.PlayerAdded:Connect(onPlayerAdded)
for _, player in Players:GetPlayers() do
	task.spawn(onPlayerAdded, player)
end
```

* Prefer `RunService.Heartbeat` (or `PreRender` and `PreSimulation` where they
fit) over a `while true do task.wait() end` loop for per-frame work, and
disconnect the connection when it's no longer needed.

## Yielding and the task library

* Use `task.wait`, `task.spawn`, `task.defer` and `task.delay`. Do not use the
deprecated `wait`, `spawn` and `delay`.

```lua
-- bad
wait(1)
spawn(doWork)

-- good
task.wait(1)
task.spawn(doWork)
```

> **Rationale:** The old functions throttle and resume at unpredictable times.
The `task` library is precise, and Selene flags the old ones.

* Say in a function's comment if it can yield, so callers know it may not
return right away. Metamethods must never yield.

* Give `WaitForChild` a timeout when the instance might never appear, and
handle the `nil` result.

## Errors

* Wrap calls that can fail for reasons outside your control in `pcall`, such as
DataStore, HTTP, MarketplaceService and TeleportService calls. Retry where it
makes sense, and log the error.

```lua
local ok, result = pcall(function()
	return coinStore:GetAsync(tostring(player.UserId))
end)

if not ok then
	warn(`Could not load coins for {player.Name}: {result}`)
	return
end
```

* For your own functions that can fail in expected ways, return a value that
says so (`nil`, `false`, or `nil` plus an error message) instead of throwing.

* Throw with `error()` or `assert()` for programmer mistakes, such as calling an
API the wrong way.

* Use `warn` for problems a developer should see, and `print` only while
debugging. Remove debugging prints before committing.

## Modules

* A ModuleScript defines one table, named after the ModuleScript, and returns
it at the end:

```lua
--!strict
local Inventory = {}

function Inventory.addItem(player: Player, itemName: string, count: number): boolean
	-- ...
	return true
end

return Inventory
```

* Use `local function` for functions only this module uses. Put public
functions on the module table with dot syntax.

> **Rationale:** You can tell from the syntax alone whether a function is
public.

* Do not set globals in a module.

* Requiring a module should have no side effects other than requiring other
modules and building its table. Do not connect events or start loops at
require time; provide a `start()` or `init()` function that the entry script
calls.

* Keep module state to what the module must own. If a module needs
configuration, make a constructor instead of a setting that changes the module
for everyone:

```lua
-- bad
local Spawner = require(ServerStorage.Spawner)
Spawner.setInterval(5)

-- good
local Spawner = require(ServerStorage.Spawner)
local spawner = Spawner.new({ interval = 5 })
```

## Classes

* Write classes like this:

```lua
--!strict
local Weapon = {}
Weapon.__index = Weapon

export type Weapon = typeof(setmetatable(
	{} :: {
		damage: number,
		_connections: { RBXScriptConnection },
	},
	Weapon
))

function Weapon.new(damage: number): Weapon
	local self = setmetatable({
		damage = damage,
		_connections = {},
	}, Weapon)

	return self
end

function Weapon.fire(self: Weapon)
	-- ...
end

function Weapon.destroy(self: Weapon)
	for _, connection in self._connections do
		connection:Disconnect()
	end
	table.clear(self._connections)
end

return Weapon
```

> **Draft choice:** This pattern lets `--!strict` check `self`. The more
familiar `function Weapon:fire()` form works too, but strict mode can't check
what `self` holds. Callers use `weapon:fire()` either way.

* The class table is `PascalCase` and named after the ModuleScript. Constructors
are called `new`.

* Do not rely on `__gc`. Roblox doesn't call it. Give classes that hold
resources a `destroy` method and call it.

## File structure

* Name script files in `PascalCase`, after the module or system they hold:
`Inventory.luau`, `WeaponController.luau`.

* Use the `.luau` extension. If you sync with
[Rojo](https://rojo.space/), use `.server.luau` for Scripts and
`.client.luau` for LocalScripts.

> **Draft choice:** `.luau` files with Rojo naming, and the layout below.

```
src/
	server/      -> ServerScriptService
	client/      -> StarterPlayer.StarterPlayerScripts
	shared/      -> ReplicatedStorage.Shared
```

## Static checking

* Code must pass Selene with `std = "roblox"` and no warnings. If a rule must
be broken, disable it on the line with a comment that says why:

```lua
-- selene: allow(shadowing) -- the inner player is the same player, renamed for the callback
```

* Code must pass Luau's type checker in strict mode with no errors in Studio's
Script Analysis window (or `luau-lsp` if you work outside Studio).

* Prefix unused parameters with `_` when a function must match a signature:

```lua
remote.OnServerEvent:Connect(function(player: Player, _payload: unknown)
	-- ...
end)
```

* For `if`/`elseif` chains where one case does nothing, write a comment in the
empty branch:

```lua
if state == "Idle" then
	-- nothing to do
elseif state == "Running" then
	updateRunning()
else
	warn(`Unknown state {state}`)
end
```
