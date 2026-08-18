![Seneca](http://senecajs.org/files/assets/seneca-logo.png)
> A [Seneca.js](http://senecajs.org) plugin

# @seneca/transport

[![npm version](https://img.shields.io/npm/v/seneca-transport.svg)](https://npmjs.com/package/seneca-transport)
[![build](https://github.com/senecajs/seneca-transport/actions/workflows/build.yml/badge.svg)](https://github.com/senecajs/seneca-transport/actions/workflows/build.yml)
[![Known Vulnerabilities](https://snyk.io/test/github/senecajs/seneca-transport/badge.svg)](https://snyk.io/test/github/senecajs/seneca-transport)

| ![Voxgig](https://www.voxgig.com/res/img/vgt01r.png) | This open source module is sponsored and supported by [Voxgig](https://www.voxgig.com). |
|---|---|

Provides HTTP, HTTPS and TCP transport channels for Seneca microservice messages.
This plugin is a built-in dependency of the main [Seneca](https://www.npmjs.com/package/seneca) module.

## Install

This plugin is included in the main Seneca module:

```sh
npm install seneca
```

To install separately:

```sh
npm install seneca-transport
```

## Quick Example

Define a simple plugin and connect two Seneca instances — a server and a client — over HTTP:

```js
function color() {
  this.add('color:red', function(args, done) {
    done(null, { hex: '#FF0000' })
  })
}

var seneca = require('seneca')

// Server: loads the plugin and listens for messages
seneca()
  .use(color)
  .listen()

// Client: connects and sends a message
seneca()
  .client()
  .act('color:red', function(err, result) {
    console.log(result) // { hex: '#FF0000' }
  })
```

## More Examples

See [test/](test/) for more usage examples.

## How-to

### How to use HTTPS

Pass a `protocol` option and provide SSL certificates via `serverOptions`:

```js
var Fs = require('fs')
var seneca = require('seneca')

seneca()
  .use(color)
  .listen({
    type: 'http',
    port: '8000',
    host: 'localhost',
    protocol: 'https',
    serverOptions: {
      key: Fs.readFileSync('path/to/key.pem', 'utf8'),
      cert: Fs.readFileSync('path/to/cert.pem', 'utf8')
    }
  })

seneca()
  .client({
    type: 'http',
    port: '8000',
    host: 'localhost',
    protocol: 'https'
  })
  .act('color:red')
```

### How to use TCP

Set `type: 'tcp'` to use a TCP transport instead of HTTP:

```js
var seneca = require('seneca')

// Server
seneca()
  .use(color)
  .listen({ type: 'tcp', port: 10201 })

// Client
seneca()
  .client({ type: 'tcp', port: 10201 })
  .act('color:red')
```

### How to debug message flow

Use the `--seneca.log` flag to filter and inspect inbound/outbound messages:

```sh
node app.js --seneca.log=type:act,regex:color:red
```

You will see entries like:

```
[TIME] vy../..15/- DEBUG act -     - IN  485n.. color:red {color=red} CLIENT
[TIME] ly../..80/- DEBUG act color - IN  485n.. color:red {color=red} f2rv..
[TIME] ly../..80/- DEBUG act color - OUT 485n.. color:red {hex=#FF0000} f2rv..
[TIME] vy../..15/- DEBUG act -     - OUT 485n.. color:red {hex=#FF0000} CLIENT
```

Each log line shows: Seneca instance ID, log level, type, plugin name, direction (`IN`/`OUT`), message ID, pattern, and data.

### How to run server and client in separate processes

**Server** (`server.js`):

```js
var seneca = require('seneca')
seneca().use(color).listen()
```

```sh
node server.js --seneca.log=type:act,regex:color:red
```

**Client** (`client.js`):

```js
var seneca = require('seneca')
seneca().client().act('color:red')
```

```sh
node client.js --seneca.log=type:act,regex:color:red
```

### How to stop all running Node.js processes

When running in server mode, processes do not exit on their own. To stop them:

```sh
killall node
```

### How to run tests

```sh
npm run test
```

### How to run tests with Docker Compose

```sh
docker-compose build
docker-compose up
```

## Motivation

Seneca plugins communicate via message patterns. This plugin provides the transport layer that allows those messages to travel between Seneca instances running in separate processes or machines — over HTTP, HTTPS or TCP — without changing the application code.

## Support

If you're using this module and need help, you can:

- Post a [github issue](https://github.com/senecajs/seneca-transport/issues)
- Tweet to [@senecajs](http://twitter.com/senecajs)
- Ask on the [Gitter](https://gitter.im/senecajs/seneca)

## API

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `type` | string | `'http'` | Transport type: `'http'` or `'tcp'` |
| `host` | string | `'0.0.0.0'` | Host to listen on or connect to |
| `port` | number | `10101` | Port to listen on or connect to |
| `path` | string | `'/act'` | URL path for HTTP transport |
| `protocol` | string | `'http'` | Protocol: `'http'` or `'https'` |
| `msgprefix` | string | `'seneca_'` | Prefix for topic names |
| `callmax` | number | `111111` | Maximum number of in-flight request/response messages |
| `msgidlen` | number | `12` | Length of message identifier string |
| `serverOptions` | object | `{}` | Node.js HTTPS server options (`key`, `cert`) |

### listen(options)

Starts a transport server. Call on the Seneca instance that provides services.

```js
seneca().use(color).listen({ type: 'http', port: 8080 })
```

### client(options)

Connects to a transport server. Call on the Seneca instance that consumes services.

```js
seneca().client({ type: 'http', port: 8080 }).act('color:red')
```

## Contributing

The [Senecajs org](https://github.com/senecajs/) encourages open participation. If you feel you can help in any way, be it with documentation, examples, extra testing, or new features please get in touch.

## Background

This plugin supports HTTP, HTTPS and TCP channels natively. For other transport mechanisms see:

- [seneca-redis-transport](https://github.com/senecajs/seneca-redis-transport) — Redis pub/sub transport
- [seneca-beanstalk-transport](https://github.com/senecajs/seneca-beanstalk-transport) — Beanstalk queue transport
- [seneca-redis-queue-transport](https://github.com/senecajs/seneca-redis-queue-transport) — Redis queue transport
- [seneca-amqp-transport](https://github.com/senecajs/seneca-amqp-transport) — AMQP transport
