This page describes some common scenarios that may come up when writing mods.

## ...add a new event type?

Put the following in the mod's `init.lua`, or a file required by it.

```lua
data:add {
   _type = "base.event"
   _id = "my_event_type",

   params = {
       { name = "param_1", type = "int", desc = "Description of this parameter." }
   },
    returns = {
       { type = "int?" }
   }
}
```

This event will have an `_id` of `<mod_id>.my_event_type`.