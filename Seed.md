
## Seed

### Constructor
```js
Seed(
    id: number,
	entrantId: number,
	placeholderName: string,
	seedNumber: number,
	placement: number,
	isBye: boolean
)
```

### Properties
* **id** 
    * number
* **entrantId** 
    * number
* **placeholderName** 
    * string
* **seedNumber** 
    * number
* **placement** 
    * number
* **isBye** 
    * boolean

### SeedOptions
```js
{
    page?: number | null,
    perPage?: number | null,
    sortBy?: string | null,
    filter?: null | {
        id?: number
        entrantName?: string
        checkInState?: number
        phaseGroupId?: number[]
        phaseId?: number[]
        eventId?: number
        search?: {
            fieldsToSearch: string[]
            searchString: string
        }
    }
}
```


----
