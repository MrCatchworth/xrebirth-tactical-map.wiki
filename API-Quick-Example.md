This document will explain simply how to add a small command to the map with your own extension.

# File Structure
Your extension is just a game extension like any other, so it follows the usual folder structure. The simplest extension is an empty folder in the game's `extensions` folder with one file, `content.xml`. That file gives the name, description, version, and other metadata of your extension. You can look at [Egosoft's example](https://www.egosoft.com:8444/confluence/display/XRWIKI/Steam+Workshop+for+X+Rebirth) for more on that.

Now we add another file, `mej_tacmap_orders.txt`. This file contains your new commands, and the map loads it automatically when the game is loaded. Despite the `.txt` extension, this is a Lua script, and the code will be run in the game's UI environment.

# Simple Command File
Let's set up our script to add nothing at all to the map, and work from there. That looks like this:
```
return {
    issuableOrders = {},
    gridOrders = {}
}
```
It looks odd, but you can indeed 'return' from a file. This is how you send your commands to be added to the map.

For our example, let's add one grid command for the bottom right of the map that makes your ships patrol their current zone. We therefore add a new table to `gridOrders`:
```
return {
    issuableOrders = {},
    gridOrders = {
        {
            buttonText = "Patrol Here",
            
            multicast = true,
            
            buttonFilter = function(order)
            end,
            
            requiresTarget = false,
            
            issue = function(order)
            end
        }
    }
}
```
Our new addition is not done yet, but it already has several members. Let's go through them:
- `buttonText`: A string that says what text the button should have on it. You have the same global functions as the game's UI here, so you can (and ideally should) use `ReadText` rather than a literal string.
- `multicast`: `true` or `false`. If this is `false`, the command will never be available when more than one ship is selected. This is needed when the command would open a new menu, but in our case there is no problem, so we set it `true`.
- `buttonFilter`: A function that returns `true` or `false`. If you return `true` the button is clickable, if `false` then it is greyed out. You use this function to inspect the selection and the map's current state, and decide whether the player should be able to click the button right now.
- `requiresTarget`: `true` or `false` again. There are two types of grid commands, ones which don't need a target and ones that do.
    - In the first case, when we have a selection and have clicked the button, we already know everything we need to know, and we issue the command immediately.
    - In the second type, we also need to know what the selected ship(s) should do the command 'to'. For example, a button to make your ships attack an enemy object. When you click the button in this case, it turns yellow, and nothing else happens yet. But the next time you right-click on something, that's used to give this command a target, and finally the command is issued.
    - In our case, we don't need a target, so we set this to `false`.
- `issue`: A function that doesn't return anything, but specifies how to actually issue the command to selected ship(s).

Notice the two functions only one argument rather than several. All the basic properties of the menu's state - selection, current space, target and such - are collected into an object and given to the functions in one go.

In fact, everything is already set up besides our two functions. First, we need to decide when the button should be enabled. We could do some funky logic to stop the player issuing this command when nothing selected has any way of fighting. But let's do the simple thing for now and say the button is always enabled:
```
...
buttonFilter = function(order)
    return true
end,
...
```

Now we just need to work out how to issue our command. When a command is issued with multiple ships selected, the map will call `issue` repeatedly, once for each ship - so `issue` will only ever deal with one ship. We use `order.subject` to refer to that ship.

In the vanilla game and any conventional mod, a command is given to a ship by sending a signal to it. The signal can have a few arguments along with it, which give extra information. You can look at the vanilla `player.default.xml` AI script for the main examples of this - here, we'll send an `attack enemies` signal, which doubles as the patrol command. We'll use the built-in Lua function `SignalObject` to send our signals. In practice the MD code that issues commands sends a `stop order` command, and then the required command after a short delay, and we should replicate that here, too. Finally, we need to get the ship's current zone, using the built-in function for that.

That gives us the following code:
```
...
issue = function(order)
    SignalObject(order.subject, "stop order")
    local zone = ConvertStringToLuaID(tostring(GetContextByClass(order.subject, sameSpaceType, false)))
    SignalObject(order.subject, "attack enemies", zone, nil, 0.2)
end
...
```

And our overall file will look like this:
```
return {
    issuableOrders = {},
    gridOrders = {
        {
            buttonText = "Patrol Here",
            
            multicast = true,
            
            buttonFilter = function(order)
                return true
            end,
            
            requiresTarget = false,
            
            issue = function(order)
                SignalObject(order.subject, "stop order")
                local zone = ConvertStringToLuaID(tostring(GetContextByClass(order.subject, sameSpaceType, false)))
                SignalObject(order.subject, "attack enemies", zone, nil, 0.2)
            end
        }
    }
}
```

Try this in-game, and you should see the new button and be able to click it. We haven't gone over right-click commands here, or targeted grid commands - see the documentation on this Wiki for full API details.