# Properties
All callback can have a `properties` parameter, this object can contain multiple members and are specified either when executing a function, or filled automatically when an event is triggered.

For example if you have a `Player` field inside the properties object, you should be able to do: (see the types.md document)
```js
let position = properties.player.position
```


# Function
Each function can only have a single callback. Trying to register the same function multiple times with result in an error.

Functions are registered using
```js
executor.registerFunction(NAME, (properties) => {
    // Your callback
})
```

Function can be executed using `/function run <name> [parameters]`, the name comes from `registerFunction` first argument, and `parameters` is optional.

Parameters are just a list of Key->NBT. Taking for example `/function run NAME key "quoted string" key2 {tag:5}` you will be able to do in code:
```js
let key = properties.key // = "quoted string"
let compound = properties.key2
let tag = compound.tag // = 5
// Or just 'properties.key2.tag'
```

# Signal
Signals are very similar to functions, except that those can have multiple listeners.

Register them like so
```js
executor.onSignal(SIGNAL_NAME, (properties) => {
    // Your callback
})
```
This is where you will be able to listen for game events such as movements.
Event signals are listed [here](https://github.com/ReWrite-Media/MineScript/blob/master/src/main/java/net/minestom/script/EventSignal.java)