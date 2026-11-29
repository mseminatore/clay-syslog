# syslog

Syslog ([RFC 5424](https://www.rfc-editor.org/rfc/rfc5424)) over UDP for Clay: a sender that
plugs into `stdlib/log`, a message parser, and a server that receives messages.

```clay
import("syslog")

log = Syslog new("127.0.0.1", 5514)
log appName("myapp") facility("local0")
log warn("disk space low")
```

## Install

```sh
clay bricks add github.com/mseminatore/clay-syslog
```

## Sending

`Syslog new(host, port)` makes a sender; the port defaults to 514, the standard syslog port.

```clay
log send("notice", "something worth noting")   // any severity, by name or number 0-7
log debug("a")  log info("b")  log notice("c")  // shortcuts for debug, info, notice,
log warn("d")   log error("e") log crit("f")    // warn, error and crit
log close
```

Severities are `emerg`, `alert`, `crit`, `error` (or `err`), `warn` (or `warning`), `notice`,
`info` and `debug`. These settings change what is sent and chain:

| Method | Sets |
|--------|------|
| `facility(name)` | the facility: `user` (the default), `daemon`, `auth`, `local0` to `local7`, and the rest of RFC 5424's names, or a number 0-23 |
| `appName(name)` | the application name field |
| `hostName(name)` | the hostname field (Clay has no hostname call, so this defaults to `-`, "unknown") |

Each message is one datagram: `<PRI>1 TIMESTAMP HOSTNAME APP-NAME - - - MESSAGE`, with the
time in UTC. The process ID, message ID and structured data are sent as `-`.

## Using stdlib/log

`Log output` (in `stdlib/log`) sends every line that passes the level filter to a block, and
`sink` makes that block:

```clay
import("stdlib/log")

log = Syslog new("loghost", 514) appName("myapp")
Log output(log sink)
Log warn("disk space low")     // sent as severity warning
```

`Log`'s levels become syslog severities (`debug`, `info`, `warn`, `error`), and its prefix, if
any, goes in front of the message. `Log output(nil)` goes back to the console. This needs a
Clay whose `stdlib/log` has `output`.

## Receiving

```clay
server = SyslogServer new(5514)
server serve { |m|
    (m get("host") + " " + m get("message")) println
}
```

`SyslogServer new(port, host)` listens on `host` (default `127.0.0.1`, so only this computer
can send to it) and `port` (default 5514; port 514 needs administrator rights on Unix, and
port 0 picks a free one, which `port` tells you). Pass `"0.0.0.0"` to accept messages from other
machines, and see [Security](#security) first.

- `receive(ms)` waits up to `ms` milliseconds and gives one message, or `nil` if none came.
- `serve(block)` calls the block with each message until the block uses `break`.
- `close` stops listening.

A message is a Dict. Fields the sender left as `-` are `nil`.

| Key | Value |
|-----|-------|
| `facility`, `severity` | numbers; `severity` 0 is `emerg`, 7 is `debug` |
| `version` | 1 for RFC 5424; 0 for older BSD-style lines |
| `timestamp`, `host`, `app`, `procid`, `msgid` | strings from the header |
| `data` | the structured data, as text |
| `message` | the text |
| `from`, `fromPort` | who sent the datagram |
| `raw` | the whole datagram |

A BSD-style (RFC 3164) line like `<34>Oct 11 22:14:15 host su: failed` has no version, so you get
`facility`, `severity` and the rest as `message`; it isn't split into fields. A datagram that
isn't syslog at all has only `raw`, `from` and `fromPort`. `Syslog parse(text)` does the same
parsing for text you got elsewhere, and gives `nil` for text with no `<PRI>`.

## Security

Syslog over UDP has no authentication, encryption or delivery guarantee (Clay has no TLS, so
RFC 5425 is not available). Datagrams can be lost, reordered, read on the way, or forged by anyone
who can reach the port. Keep servers on loopback or a trusted network, don't send secrets in log
messages, and treat received text as untrusted input (it can hold control characters).

## Develop

```sh
clay tests/test_syslog.clay
```

The tests that use the network talk to a server in the same program over loopback.
