 We can refactor the typical try/catch:

```javascript
notesRouter.delete('/:id', async (request, response, next) => {
  try {
    await Note.findByIdAndDelete(request.params.id)
    response.status(204).end()
  } catch (exception) {
    next(exception)
  }
})
```

Install: `npm install express-async-errors`.

Import like this: `require('express-async-errors')`.

And now we have this:

```javascript
notesRouter.delete('/:id', async (request, response) => {
  await Note.findByIdAndDelete(request.params.id)
  response.status(204).end()
})
```

Due to the library, we no longer need the next(exception) call. 

The library handles everything under the hood. If an exception occurs in an async route, execution is automatically passed to the error handling middleware.