
## StreamQueue
A StreamQueue is a Queue of [GGSets](#ggset) that are in line to be played on a [Stream](#stream)

### Constructor
```js
StreamQueue(
    stream: Stream,
    sets: GGSet[]
)
```

### Properties
* **stream** 
    * [Stream](#stream)
* **sets** 
    * [GGSet](#ggset)[]

### Methods
* **getStream()**
    * get the associated [Stream](#stream) object
    * return [Stream](#stream)
* **getSets()**
    * get a list of GGSets queued to be played on the [Stream](#stream)
    * return [GGSet](#ggset)[]

----
