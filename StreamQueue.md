
## StreamQueue
A StreamQueue is a Queue of [GGSets](https://github.com/BrandonCookeDev/smashgg.js/wiki/GGSet) that are in line to be played on a [Stream](https://github.com/BrandonCookeDev/smashgg.js/wiki/Stream)

### Constructor
```js
StreamQueue(
    stream: Stream,
    sets: GGSet[]
)
```

### Properties
* **stream** 
    * [Stream](https://github.com/BrandonCookeDev/smashgg.js/wiki/Stream)
* **sets** 
    * [GGSet](https://github.com/BrandonCookeDev/smashgg.js/wiki/GGSet)[]

### Methods
* **getStream()**
    * get the associated [Stream](https://github.com/BrandonCookeDev/smashgg.js/wiki/Stream) object
    * return [Stream](https://github.com/BrandonCookeDev/smashgg.js/wiki/Stream)
* **getSets()**
    * get a list of GGSets queued to be played on the [Stream](https://github.com/BrandonCookeDev/smashgg.js/wiki/Stream)
    * return [GGSet](https://github.com/BrandonCookeDev/smashgg.js/wiki/GGSet)[]

----
