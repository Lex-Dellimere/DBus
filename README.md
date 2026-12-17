# dbus

A D-Bus client and service library in pure Mettle. It connects to the session or system bus
over a Unix socket, calls methods, listens for signals, serves objects and passes file
descriptors, with blocking calls and a dispatch function for your own poll loop. Linux only.

## Add it

```bash
mbuild get dbus
```

Then `import "dbus/dbus";`.

## Example

```mettle
import "std/io";
import "std/core";
import "dbus/dbus";

fn main() -> int32 {
  var c: DbusConn* = match (dbus_session()) {
    case Ok(v): v,
    case Err(e): return 1,
  };
  defer dbus_disconnect(c);
  var bus: string = "org.freedesktop.DBus";
  var m: DbusMsg* = dbus_new_call(bus, "/org/freedesktop/DBus", bus, "ListNames");
  var r: DbusMsg* = match (dbus_call(c, m, -1)) {
    case Ok(v): v,
    case Err(e): return 1,
  };
  defer dbus_msg_free(r);
  var it: DbusIter = dbus_iter(r);
  var names: DbusIter = dbus_enter(&it);
  while dbus_iter_type(&names) != 0 {
    println(dbus_get_str(&names));
  }
  return 0;
}
```

`examples/screencast` asks the desktop portal for a screen stream and prints the PipeWire
fd and node id.

## API

See [docs/api.md](docs/api.md).

## License

Apache-2.0. See [LICENSE](LICENSE).
