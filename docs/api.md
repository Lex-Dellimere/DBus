# dbus API

Import `dbus/dbus`. Every name starts with `dbus_`, `Dbus` or `DBUS_`.

## Connections

| Function | |
|---|---|
| `dbus_session() -> Result<DbusConn*, string>` | Connects to the session bus from `DBUS_SESSION_BUS_ADDRESS`, else `$XDG_RUNTIME_DIR/bus`. |
| `dbus_system() -> Result<DbusConn*, string>` | Connects to the system bus from `DBUS_SYSTEM_BUS_ADDRESS`, else `/var/run/dbus/system_bus_socket`. |
| `dbus_connect(address: string) -> Result<DbusConn*, string>` | Connects to a `unix:path=` or `unix:abstract=` address, authenticates and says Hello. |
| `dbus_disconnect(c: DbusConn*)` | Closes the socket and frees the connection. |
| `dbus_unique_name(c: DbusConn*) -> string` | The name the bus gave this connection, such as `:1.42`. |
| `dbus_connected(c: DbusConn*) -> bool` | False once the bus has closed the connection. |
| `dbus_fd(c: DbusConn*) -> int64` | The socket, to wait on for input in your own poll loop. |
| `dbus_pending(c: DbusConn*) -> bool` | True while read messages wait in the queue; dispatch them before polling again. |
| `dbus_dispatch(c: DbusConn*, timeout_ms: int64) -> int32` | Runs handlers for queued and new messages, waiting up to `timeout_ms` (-1 forever) when none are queued; returns the count, or -1 once disconnected. |

## Calls and signals

| Function | |
|---|---|
| `dbus_send(c: DbusConn*, m: DbusMsg*) -> Result<uint32, string>` | Sends `m`, frees it and returns its serial. |
| `dbus_call(c: DbusConn*, m: DbusMsg*, timeout_ms: int64) -> Result<DbusMsg*, DbusError>` | Sends `m`, frees it and waits for the reply; -1 waits 25 s. |
| `dbus_call_async(c: DbusConn*, m: DbusMsg*, handler: fn(DbusConn*, DbusMsg*, rawptr) -> void, data: rawptr) -> Result<uint32, string>` | Sends `m`; `dbus_dispatch` passes the reply or error to `handler`. |
| `dbus_on_signal(c: DbusConn*, sender: string, path: string, iface: string, member: string, handler: fn(DbusConn*, DbusMsg*, rawptr) -> void, data: rawptr) -> Result<int64, DbusError>` | Adds a match rule and calls `handler` for each fitting signal; empty strings match anything. |
| `dbus_off_signal(c: DbusConn*, id: int64)` | Removes a match added by `dbus_on_signal`. |
| `dbus_request_name(c: DbusConn*, name: string, flags: uint32) -> Result<uint32, DbusError>` | Asks for a well-known name; returns a `DBUS_NAME_PRIMARY`..`DBUS_NAME_ALREADY_OWNER` code. |
| `dbus_release_name(c: DbusConn*, name: string) -> Result<uint32, DbusError>` | Gives a well-known name back. |

`DbusError` holds `name` and `text`. They stay valid until the next call on the connection.
Local failures use `org.freedesktop.DBus.Error.Disconnected`, `.NoReply` and `.InvalidArgs`.

## Serving objects

| Function | |
|---|---|
| `dbus_export(c: DbusConn*, path: string, iface: string, handler: fn(DbusConn*, DbusMsg*, rawptr) -> DbusMsg*, data: rawptr) -> bool` | Routes calls to `iface` on `path` to `handler`, which returns the reply, or 0 for an unknown method. |
| `dbus_unexport(c: DbusConn*, path: string, iface: string)` | Stops serving `iface` on `path`. |

Calls arrive through `dbus_dispatch`. `org.freedesktop.DBus.Peer.Ping` is answered for every
connection.

## Messages

| Function | |
|---|---|
| `dbus_new_call(dest: string, path: string, iface: string, member: string) -> DbusMsg*` | A method call. |
| `dbus_new_signal(path: string, iface: string, member: string) -> DbusMsg*` | A signal. |
| `dbus_new_return(call: DbusMsg*) -> DbusMsg*` | The reply to `call`. |
| `dbus_new_error(call: DbusMsg*, name: string, text: string) -> DbusMsg*` | An error reply to `call`. |
| `dbus_msg_free(m: DbusMsg*)` | Frees a message and closes its descriptors. |
| `dbus_msg_encode(m: DbusMsg*, serial: uint32) -> Result<string, string>` | The message as bytes, in a block the caller frees. |
| `dbus_msg_parse(p: uint8*, n: int64) -> Result<DbusMsg*, string>` | Checks and parses one message of either byte order. |

A `DbusMsg` has the fields `kind` (`DBUS_METHOD_CALL`, `DBUS_METHOD_RETURN`, `DBUS_ERROR`,
`DBUS_SIGNAL`), `flags`, `serial`, `reply_serial`, `path`, `iface`, `member`, `error_name`,
`dest`, `sender` and `sig`. Messages a handler receives are freed after it returns.

## Writing a body

| Function | |
|---|---|
| `dbus_put_u8(m: DbusMsg*, v: uint8)` | Appends a byte (`y`). |
| `dbus_put_bool(m: DbusMsg*, v: bool)` | Appends a boolean (`b`). |
| `dbus_put_i16(m: DbusMsg*, v: int16)` | Appends `n`. |
| `dbus_put_u16(m: DbusMsg*, v: uint16)` | Appends `q`. |
| `dbus_put_i32(m: DbusMsg*, v: int32)` | Appends `i`. |
| `dbus_put_u32(m: DbusMsg*, v: uint32)` | Appends `u`. |
| `dbus_put_i64(m: DbusMsg*, v: int64)` | Appends `x`. |
| `dbus_put_u64(m: DbusMsg*, v: uint64)` | Appends `t`. |
| `dbus_put_f64(m: DbusMsg*, v: float64)` | Appends `d`. |
| `dbus_put_str(m: DbusMsg*, s: string)` | Appends a UTF-8 string (`s`). |
| `dbus_put_path(m: DbusMsg*, s: string)` | Appends an object path (`o`). |
| `dbus_put_sig(m: DbusMsg*, s: string)` | Appends a signature (`g`). |
| `dbus_put_fd(m: DbusMsg*, fd: int64)` | Appends a duplicate of `fd` (`h`); the caller keeps its own. |
| `dbus_open_array(m: DbusMsg*, elem: string)` | Starts an array of `elem`, such as `"s"` or `"{{sv}"` (a literal `{` in Mettle is `{{`). |
| `dbus_open_struct(m: DbusMsg*)` | Starts a struct. |
| `dbus_open_dict(m: DbusMsg*)` | Starts a dict entry inside an array. |
| `dbus_open_variant(m: DbusMsg*, sig: string)` | Starts a variant holding one value of type `sig`. |
| `dbus_end(m: DbusMsg*)` | Ends the innermost open container. |

A mistake while writing is kept and reported by `dbus_send`, which also checks the body
against its signature.

## Reading a body

| Function | |
|---|---|
| `dbus_iter(m: DbusMsg*) -> DbusIter` | A reader at the start of the body. |
| `dbus_iter_type(it: DbusIter*) -> int32` | The type code at the cursor, such as `'s'`, or 0 at the end. |
| `dbus_iter_sig(it: DbusIter*) -> string` | The complete type at the cursor, such as `"a{sv}"`. |
| `dbus_iter_ok(it: DbusIter*) -> bool` | False once any read on this message asked for the wrong type. |
| `dbus_get_u8(it: DbusIter*) -> uint8` | Reads `y`. |
| `dbus_get_bool(it: DbusIter*) -> bool` | Reads `b`. |
| `dbus_get_i16(it: DbusIter*) -> int16` | Reads `n`. |
| `dbus_get_u16(it: DbusIter*) -> uint16` | Reads `q`. |
| `dbus_get_i32(it: DbusIter*) -> int32` | Reads `i`. |
| `dbus_get_u32(it: DbusIter*) -> uint32` | Reads `u`. |
| `dbus_get_i64(it: DbusIter*) -> int64` | Reads `x`. |
| `dbus_get_u64(it: DbusIter*) -> uint64` | Reads `t`. |
| `dbus_get_f64(it: DbusIter*) -> float64` | Reads `d`. |
| `dbus_get_str(it: DbusIter*) -> string` | Reads `s`, `o` or `g`; the view lasts as long as the message. |
| `dbus_get_fd(it: DbusIter*) -> int64` | Reads `h` as a new descriptor the caller closes, or -1. |
| `dbus_enter(it: DbusIter*) -> DbusIter` | A reader inside the array, struct, dict entry or variant at the cursor; the cursor moves past it. |
| `dbus_skip(it: DbusIter*)` | Moves past one value. |

## Checks

| Function | |
|---|---|
| `dbus_sig_valid(s: string) -> bool` | True for a valid signature. |
| `dbus_path_valid(s: string) -> bool` | True for a valid object path. |

## In a poll loop

Wait on `dbus_fd(c)` for input, then call `dbus_dispatch(c, 0)`. A blocking `dbus_call`
can read signals and calls while it waits for its reply; they stay queued, so call
`dbus_dispatch(c, 0)` while `dbus_pending(c)` is true.
