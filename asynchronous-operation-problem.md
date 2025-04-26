### How to prevent each iteration of the forEach loop from generating its own asynchronous operation

```javascript
beforeEach(async () => {
  await Note.deleteMany({})

  const noteObjects = helper.initialNotes.map(note => new Note(note))
  const promiseArray = noteObjects.map(note => note.save())
  await Promise.all(promiseArray)
})
```
*Promise.all* executes the promises in parallel. To avoid this, we can do the following:

```javascript
beforeEach(async () => {
  await Note.deleteMany({})

  for (let note of helper.initialNotes) {
    let noteObject = new Note(note)
    await noteObject.save()
  }
})
```

Now the promises are resolved in the order they are within the array.