# Properties
All callback can have a `properties` parameter, this object can contain multiple members and are specified either when executing a function, or filled automatically when an event is triggered.

For example if you have a `Player` field inside the properties object, you should be able to do: (see the types.md document)
```js
let position = properties.player.position
```
# Signal
Signals are all-purpose listeners.
Register them like so
```js
executor.onSignal(SIGNAL_NAME, (properties) => {
    // Your callback
})
```
This is where you will be able to listen for game events such as movements.
Event signals are listed [here](https://github.com/ReWrite-Media/MineScript/blob/master/src/main/java/net/minestom/script/EventSignal.java)