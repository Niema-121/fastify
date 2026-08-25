<h1 align="center">Fastify</h1>

## Migrating from Express

This guide maps common [Express](https://expressjs.com/) patterns to their
Fastify counterparts. It is meant to be read side by side with an existing
Express application: find the pattern in use, copy the Fastify version, repeat.

Most of the work is mechanical. The concepts that require some thought are
[hooks](../Reference/Hooks.md) (which replace middleware),
[encapsulation](../Reference/Encapsulation.md) (which replaces routers and
`app.locals`), and [schemas](../Reference/Validation-and-Serialization.md)
(which replace hand-written validation).

### Quick reference
<a id="quick-reference"></a>

| Express | Fastify |
| --- | --- |
| `express()` | `Fastify()` |
| `app.listen(3000)` | `app.listen({ port: 3000 })` |
| `app.get('/:id', handler)` | `app.get('/:id', handler)` |
| `app.all('/', handler)` | `app.route({ method: [...], url: '/', handler })` |
| `app.use(middleware)` | `app.addHook('onRequest', hook)` |
| `app.use('/api', router)` | `app.register(plugin, { prefix: '/api' })` |
| `app.use(errorHandler)` | `app.setErrorHandler(handler)` |
| `app.use(notFound)` | `app.setNotFoundHandler(handler)` |
| `app.set('x', value)` | `app.decorate('x', value)` |
| `app.locals.x` | `app.decorate('x', value)` |
| `req.params`, `req.query` | `request.params`, `request.query` |
| `req.body` | `request.body` |
| `req.get('header')` | `request.headers['header']` |
| `res.locals.x` | `request.x` via `decorateRequest` |
| `res.status(201)` | `reply.code(201)` |
| `res.json(payload)` | `reply.send(payload)` or `return payload` |
| `res.send('text')` | `reply.send('text')` |
| `res.sendStatus(204)` | `reply.code(204).send()` |
| `res.set('header', v)` | `reply.header('header', v)` |
| `res.redirect(url)` | `reply.redirect(url)` |
| `res.type('text/csv')` | `reply.type('text/csv')` |
| `next(err)` | `throw err` |
| `express.json()` | built in |
| `express.urlencoded()` | [`@fastify/formbody`][formbody] |
| `express.static()` | [`@fastify/static`][static] |
| `supertest(app)` | `app.inject()` |

### The first server
<a id="first-server"></a>

Express:

```js
const express = require('express')
const app = express()

app.use(express.json())

app.get('/', (req, res) => {
  res.json({ hello: 'world' })
})

app.listen(3000, () => console.log('listening on 3000'))
```

Fastify:

```js
const Fastify = require('fastify')
const app = Fastify({ logger: true })

app.get('/', async () => {
  return { hello: 'world' }
})

app.listen({ port: 3000 }, (err) => {
  if (err) {
    app.log.error(err)
    process.exit(1)
  }
})
```

Notable differences:

* JSON body parsing and JSON serialization are built in. There is no
  `express.json()` equivalent to register.
* `listen` takes an options object. Passing a bare port number is not
  supported, and the default host is `localhost` rather than all interfaces.
  Inside a container, use `{ port: 3000, host: '0.0.0.0' }`.
* Returning a value from an `async` handler sends it as the response, so most
  handlers never touch `reply`.
* Fastify ships with a [logger](../Reference/Logging.md), so `morgan` and
  friends are not needed.

### Routing
<a id="routing"></a>

The shorthand methods have the same signature as in Express, and parametric
paths use the same `:param` syntax:

```js
app.get('/user/:id', async (request) => {
  return getUser(request.params.id)
})

app.post('/user', async (request, reply) => {
  const user = await createUser(request.body)
  reply.code(201)
  return user
})
```

Differences worth knowing before moving routes over:

* Multiple handlers per route (`app.get('/', authenticate, handler)`) are not
  supported. Move the extra handlers into route-level hooks such as
  `preHandler`, as shown in [Middleware](#middleware).
* Regular expression paths are written as `/user/:id(^\\d+)`, and the
  catch-all is `/*` rather than `*`.
* Fastify does not fall through to the next matching route. A route matches or
  the request gets a `404`, so ordering does not matter.
* `app.all()` does not exist. Use the full route declaration with a list of
  methods:

```js
app.route({
  method: ['GET', 'POST'],
  url: '/',
  handler: async (request) => ({ method: request.method })
})
```

### Routers become plugins
<a id="routers"></a>

An Express router is a mountable set of routes and middleware. In Fastify the
same job is done by a [plugin](../Reference/Plugins.md): a function that
receives an encapsulated instance and registers things on it.

Express:

```js
// routes/user.js
const router = require('express').Router()

router.use(authenticate)
router.get('/:id', (req, res) => res.json(req.user))

module.exports = router

// app.js
app.use('/user', require('./routes/user'))
```

Fastify:

```js
// routes/user.js
module.exports = async function userRoutes (app, opts) {
  app.addHook('onRequest', authenticate)

  app.get('/:id', async (request) => request.user)
}

// app.js
app.register(require('./routes/user'), { prefix: '/user' })
```

The hook added inside the plugin only runs for routes registered in that plugin
and its children, which is the behavior of `router.use`. This scoping applies
to decorators and content type parsers too. See
[Encapsulation](../Reference/Encapsulation.md) for the full model, and
[`fastify-plugin`](https://github.com/fastify/fastify-plugin) for the escape
hatch used when a plugin should affect its parent scope instead.

### Sending responses
<a id="responses"></a>

`reply` replaces `res` and its methods are chainable:

```js
app.get('/', async (request, reply) => {
  reply
    .code(201)
    .header('x-custom', 'value')
    .type('application/json')
    .send({ created: true })
})
```

Common conversions:

```js
res.json(payload)        // reply.send(payload)
res.status(404).end()    // reply.code(404).send()
res.sendStatus(204)      // reply.code(204).send()
res.set('x-foo', 'bar')  // reply.header('x-foo', 'bar')
res.redirect('/login')   // reply.redirect('/login')
res.redirect(301, '/a')  // reply.redirect('/a', 301)
res.type('text/csv')     // reply.type('text/csv')
res.end()                // reply.send()
```

Streams and buffers can be passed to `send` directly, as in Express:

```js
app.get('/report.csv', async (request, reply) => {
  reply.type('text/csv')
  return fs.createReadStream('report.csv')
})
```

Two rules have no Express equivalent and cause most early mistakes:

* In an `async` handler, either `return` the payload or call `reply.send()`,
  never both. Returning `reply` itself is also valid and is the way to tell
  Fastify that the response was already sent.
* In a callback-style handler, `reply.send()` must be called explicitly.
  Nothing is sent by returning a value.

### Middleware becomes hooks
<a id="middleware"></a>

Express middleware runs in registration order and calls `next()`. Fastify
splits the request lifecycle into named [hooks](../Reference/Hooks.md), and the
hook determines what is available:

| Express middleware does | Fastify hook |
| --- | --- |
| authentication, rate limiting, redirects | `onRequest` |
| body inspection or mutation | `preValidation` |
| work that needs the validated body | `preHandler` |
| response payload mutation | `onSend` |
| logging and metrics after the response | `onResponse` |

`onRequest` runs before the body is parsed, so it is both the cheapest place to
reject a request and the wrong place to read `request.body`.

Application-wide middleware:

```js
// Express
app.use((req, res, next) => {
  req.requestTime = Date.now()
  next()
})

// Fastify
app.decorateRequest('requestTime', null)
app.addHook('onRequest', async (request) => {
  request.requestTime = Date.now()
})
```

Per-route middleware:

```js
// Express
app.get('/private', authenticate, (req, res) => res.json(req.user))

// Fastify
app.get('/private', { preHandler: authenticate }, async (request) => {
  return request.user
})
```

Short-circuiting a request, the equivalent of responding without calling
`next()`:

```js
app.addHook('onRequest', async (request, reply) => {
  if (!request.headers.authorization) {
    return reply.code(401).send({ error: 'Unauthorized' })
  }
})
```

Returning the `reply` (or awaiting `reply.send()`) stops the lifecycle. To
signal an error, `throw` instead of calling `next(err)`.

Hooks can also use the callback style, which keeps the shape of the Express
code being ported:

```js
app.addHook('onRequest', (request, reply, done) => {
  request.requestTime = Date.now()
  done()
})
```

Do not mix the two styles in one hook: an `async` hook must not call `done`.

#### Keeping existing Express middleware
<a id="middleware-compat"></a>

For middleware that cannot be rewritten immediately, register
[`@fastify/middie`][middie] to get `app.use()` back:

```js
await app.register(require('@fastify/middie'))
app.use(require('some-express-middleware')())
```

[`@fastify/express`][express-plugin] goes further and runs a full Express
instance inside Fastify, which is useful for middleware that relies on Express
specifics such as `res.locals` or `app.set`. Both plugins add overhead, and
middleware registered through them cannot use the Fastify `request` and `reply`
APIs, so treat them as a migration step rather than a destination.

### Error handling
<a id="errors"></a>

Express requires an error-handling middleware with four arguments and an
explicit `next(err)`. In Fastify, throwing is enough: `async` handler
rejections and synchronous throws are both routed to the error handler.

```js
// Express
app.get('/user/:id', async (req, res, next) => {
  try {
    const user = await getUser(req.params.id)
    if (!user) {
      const err = new Error('Not found')
      err.status = 404
      throw err
    }
    res.json(user)
  } catch (err) {
    next(err)
  }
})

app.use((err, req, res, next) => {
  res.status(err.status || 500).json({ error: err.message })
})
```

```js
// Fastify
const createError = require('@fastify/error')
const NotFound = createError('USER_NOT_FOUND', 'User %s not found', 404)

app.get('/user/:id', async (request) => {
  const user = await getUser(request.params.id)
  if (!user) throw new NotFound(request.params.id)
  return user
})

app.setErrorHandler((error, request, reply) => {
  request.log.error(error)
  reply.code(error.statusCode ?? 500).send({ error: error.message })
})
```

Points to keep in mind:

* Fastify has a default error handler, so an application without
  `setErrorHandler` still returns a JSON error instead of an HTML stack trace.
* Use `statusCode` on the error object, not `status`.
* Error handlers are encapsulated. One set inside a plugin only handles errors
  from that plugin's scope, which replaces per-router error middleware.
* `setNotFoundHandler` replaces the catch-all middleware appended after every
  route, and it is also encapsulated per prefix.

### Validation
<a id="validation"></a>

Express applications typically validate inside the handler or with a library
such as `express-validator`. Fastify accepts a
[JSON Schema](../Reference/Validation-and-Serialization.md) per route and
validates the body, query string, path parameters, and headers before the
handler runs. Validation failures become `400` responses automatically.

```js
app.post('/user', {
  schema: {
    body: {
      type: 'object',
      required: ['email'],
      properties: {
        email: { type: 'string', format: 'email' },
        age: { type: 'integer', minimum: 0 }
      }
    },
    response: {
      201: {
        type: 'object',
        properties: {
          id: { type: 'string' }
        }
      }
    }
  }
}, async (request, reply) => {
  const user = await createUser(request.body)
  reply.code(201)
  return user
})
```

Two behaviors differ from Express and are easy to miss:

* Path and query parameters are coerced to the declared types, so
  `request.params.id` can be a number instead of a string.
* A `response` schema is a serialization filter as well as documentation:
  properties not listed in it are removed from the payload. This is a
  significant speedup, and a common surprise when fields silently disappear.

### Body parsing
<a id="body-parsing"></a>

`application/json` and `text/plain` are handled out of the box. Other content
types need a parser or a plugin:

| Express | Fastify |
| --- | --- |
| `express.json()` | built in |
| `express.text()` | built in |
| `express.urlencoded()` | [`@fastify/formbody`][formbody] |
| `multer` | [`@fastify/multipart`][multipart] |
| `express.raw()` | `addContentTypeParser` with `parseAs: 'buffer'` |

Custom parsers are registered per content type:

```js
app.addContentTypeParser('application/xml', { parseAs: 'string' },
  (request, body, done) => {
    try {
      done(null, parseXml(body))
    } catch (err) {
      done(err)
    }
  })
```

The raw body needed for webhook signature checks is available the same way:

```js
app.addContentTypeParser('application/json', { parseAs: 'buffer' },
  (request, body, done) => {
    request.rawBody = body
    done(null, JSON.parse(body.toString('utf8')))
  })
```

See [ContentTypeParser](../Reference/ContentTypeParser.md) for details.

### Plugin equivalents for common middleware
<a id="plugins"></a>

| Express | Fastify |
| --- | --- |
| `cors` | [`@fastify/cors`](https://github.com/fastify/fastify-cors) |
| `helmet` | [`@fastify/helmet`](https://github.com/fastify/fastify-helmet) |
| `compression` | [`@fastify/compress`](https://github.com/fastify/fastify-compress) |
| `cookie-parser` | [`@fastify/cookie`](https://github.com/fastify/fastify-cookie) |
| `express-session` | [`@fastify/session`](https://github.com/fastify/session) |
| `express-rate-limit` | [`@fastify/rate-limit`](https://github.com/fastify/fastify-rate-limit) |
| `express.static` | [`@fastify/static`][static] |
| `multer` | [`@fastify/multipart`][multipart] |
| `passport` | [`@fastify/passport`](https://github.com/fastify/fastify-passport) |
| `http-proxy-middleware` | [`@fastify/http-proxy`](https://github.com/fastify/fastify-http-proxy) |
| `morgan` | built-in logger |
| `app.set('view engine')` | [`@fastify/view`](https://github.com/fastify/point-of-view) |
| `swagger-ui-express` | [`@fastify/swagger`](https://github.com/fastify/fastify-swagger) |

Registration replaces `app.use`, and options are passed as the second argument:

```js
// Express
app.use(cors({ origin: 'https://example.com' }))
app.use('/public', express.static('public'))

// Fastify
await app.register(require('@fastify/cors'), {
  origin: 'https://example.com'
})
await app.register(require('@fastify/static'), {
  root: path.join(__dirname, 'public'),
  prefix: '/public/'
})
```

The [Ecosystem](./Ecosystem.md) page lists the core and community plugins.

### Shared state: `app.set`, `app.locals`, and `res.locals`
<a id="decorators"></a>

Express stores shared values on the app or per request on `res.locals`.
Fastify uses [decorators](../Reference/Decorators.md), which are faster because
the shape of the object stays predictable.

```js
// Express
app.locals.db = db
app.use((req, res, next) => {
  res.locals.user = getUser(req)
  next()
})

// Fastify
app.decorate('db', db)
app.decorateRequest('user', null)
app.addHook('onRequest', async (request) => {
  request.user = await getUser(request)
})
```

Inside a handler, `app.locals.db` becomes `app.db` (or `this.db` in a
non-arrow handler, and `request.server.db`), and `res.locals.user` becomes
`request.user`.

Declare request decorators with `decorateRequest` before using them, and avoid
sharing a mutable reference across requests: pass a factory, or set the value
in a hook.

### Logging
<a id="logging"></a>

Replace `morgan` and ad hoc `console.log` calls with the built-in
[Pino](https://getpino.io) logger. Request logs are emitted automatically and
carry a request id:

```js
const app = Fastify({
  logger: {
    level: 'info',
    redact: ['req.headers.authorization']
  }
})

app.get('/', async (request) => {
  request.log.info({ userId: request.user.id }, 'handling request')
  return { ok: true }
})
```

Use `request.log` inside handlers and hooks so entries stay correlated, and
`app.log` for startup and shutdown messages. See
[Logging](../Reference/Logging.md).

### Testing
<a id="testing"></a>

`app.inject()` replaces `supertest`. It calls the route stack without opening a
socket, so no server needs to be started or torn down:

```js
// Express with supertest
const res = await request(app).post('/user').send({ email: 'a@b.co' })
assert.equal(res.status, 201)

// Fastify
const res = await app.inject({
  method: 'POST',
  url: '/user',
  payload: { email: 'a@b.co' }
})
assert.equal(res.statusCode, 201)
assert.deepStrictEqual(res.json(), { id: '1' })
```

Export a function that builds the instance (an `app.js` exporting
`buildApp()`, with `server.js` calling `listen`) so tests can build a fresh
instance per file. See [Testing](./Testing.md).

### Migrating incrementally
<a id="incremental"></a>

A large application does not have to move in one commit. A workable order:

1. Wrap the Express app in Fastify with [`@fastify/express`][express-plugin],
   so it keeps serving every route unchanged.
2. Replace middleware with hooks or plugin equivalents, starting with the
   application-wide ones.
3. Move routers over one at a time as Fastify plugins registered with a
   `prefix`, deleting the Express router once its replacement serves the
   prefix.
4. Add schemas to the migrated routes, then delete the manual validation.
5. Remove `@fastify/express` once no Express-specific code is left.

### Checklist of common surprises
<a id="gotchas"></a>

* `app.listen(3000)` must become `app.listen({ port: 3000 })`, and the default
  host is `localhost`.
* Calling `reply.send()` and returning a payload from the same `async` handler
  is an error. Pick one.
* `reply.send()` does not stop execution the way `return res.json()` idiom
  suggests. Return afterwards, or return the `reply`.
* Route registration is asynchronous. Wait for `listen()`, or call
  `await app.ready()` before injecting or inspecting routes.
* `request.body` is `undefined` in `onRequest` hooks. Use `preValidation` or
  `preHandler`.
* Response schemas strip undeclared properties.
* Query and path parameters are type-coerced when a schema declares them.
* Middleware ordering tricks do not carry over: routes match exactly and never
  fall through to a later route.
* Decorators must be declared before the routes and hooks that use them, and
  they are scoped to the plugin that declares them.

[formbody]: https://github.com/fastify/fastify-formbody
[static]: https://github.com/fastify/fastify-static
[multipart]: https://github.com/fastify/fastify-multipart
[middie]: https://github.com/fastify/middie
[express-plugin]: https://github.com/fastify/fastify-express
