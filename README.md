<h1 align="center"><img src="docs/title.png" alt="link-c" width="255"></h1>

link-c is a single-header C99 library for C and C++ game-plugin developers to connect games as hosts or guests through the rewrite-bridge passthrough link protocol.

Native macOS builds require macOS 11.0 or newer. Set `MACOSX_DEPLOYMENT_TARGET=11.0`
when compiling native libraries or executables; positional vector I/O uses the system
`preadv` introduced in macOS 11.0. When compiling this header with a deployment target below
11.0, the reader selects bounded `pread` copies at compile time and never calls `preadv`.
Other requirements on older macOS versions have not been validated; the supported minimum remains 11.0.

When using `add_subdirectory(link-c)` from a CMake parent project, set
`CMAKE_OSX_DEPLOYMENT_TARGET` to at least `11.0` before the parent's first `project()` call.
The parent controls this cached setting; adding the subproject does not raise an existing target.
The standalone CMake build and Makefile default to 11.0.


A single-header **C99** implementation of the **rewrite-bridge passthrough link protocol v1** (contract
revision 9), so that a game mod written in C or C++ (an SKSE or F4SE plugin, a ScriptHookV script, an Unreal
or other native plugin) can be a **host** or a **guest** next to any other game or rewrite that speaks it.
The protocol is defined by `docs/CONTRACT.md` in the rewrite-bridge repository; this library is one
implementation of it. The Rust crate, [link-java](https://github.com/patodois/link-java), [link-cs](https://github.com/patodois/link-cs)
and this library are the four implementations, and they talk to each other (see "Interop").

**Adding this to a game.** Read the [guide to adding a game](https://github.com/patodois/rewrite-bridge/blob/main/docs/INTEGRATING.md) first: it says whether to build a host or a guest, and has a host loop and a guest loop that compile against `rewrite_link.h` and were run against rewrite-bridge's `fake_host` and `fake_guest`. This library has not been run inside SKSE, F4SE, ScriptHookV or Unreal; the guide lists what is untested.

- One file, `rewrite_link.h`, in the style of the stb libraries: `#define REWRITE_LINK_IMPLEMENTATION` in
  exactly one `.c` or `.cpp` file, plain `#include` everywhere else.
- C99, and it compiles as C++ (`extern "C"`). Nothing but the C library and the platform: POSIX sockets and
  `pread`/`preadv` for Unix readers and `mmap` for writers, Winsock and `MapViewOfFile` on Windows. No threads are created.
- Everything binds and connects to `127.0.0.1` only.
- No global state. The few allocations are listed at the top of the header; `REWRITE_LINK_MALLOC`,
  `REWRITE_LINK_REALLOC` and `REWRITE_LINK_FREE` replace the allocator.
- Licence: MIT OR Apache-2.0.

The functions are prefixed `rbl_` (the prefix the contract uses for its C layouts in section 10, which this
header defines with the same names: `rbl_header`, `rbl_camera`, `rbl_pose`, ...), so they do not collide with
anything in a large plugin project.

### Migrating pixel consumers to 0.3.0

`RBL_EV_FRAME` is an unvalidated announcement. `Link` no longer filters its number before
checking a slot. Present frames with `rbl_pixel_reader_read_latest`; the raw `read_frame`
and `read` APIs remain available for inspection and re-reading. Passing `NULL` for depth
omits that plane. Only a successful copy advances order; reader stats include `stale`.
Output buffers are valid only after `RBL_OK`, and may contain partial or old bytes on failure.
On a new frame channel, session loss, or `RBL_MISS_GONE`, close the old reader and clear the
cached image, even if the replacement cannot be opened. Discard asynchronous results from
replaced readers. A null frame pointer returns `RBL_ERR_ARGS` without changing counters.
This minor version is intentionally incompatible with old presentation consumers despite
unchanged source signatures. See [PIXEL-IO.md](PIXEL-IO.md).


## A host in 20 lines

```c
#define REWRITE_LINK_IMPLEMENTATION
#include "../rewrite_link.h"
#include <stdio.h>
extern int game_running(void); /* your frame loop; the game paces it */
int main(void) {
    rbl_config cfg; rbl_link* link = NULL; rbl_event ev[64];
    rbl_config_init(&cfg, "My Game");                  /* listens on 127.0.0.1:47800 */
    if (rbl_link_host(&cfg, &link) != RBL_OK) return 1;
    while (game_running()) {
        int i, n = rbl_link_poll(link, ev, 64);         /* never blocks; sends the heartbeats */
        for (i = 0; i < n; i++)
            if (ev[i].type == RBL_EV_POSES) printf("%u poses\n", ev[i].u.poses.count);
        if (rbl_link_is_connected(link)) {              /* once per rendered frame */
            rbl_camera cam; const float eye[3] = {0, 2, 8}, at[3] = {0, 1, 0};
            rbl_camera_look_at(&cam, eye, at, 1.0f, 0.1f, 1000.0f, 1280, 720);
            rbl_link_send_camera(link, &cam, NULL);
        }
    }
    rbl_link_close(link);
}
```

## A guest in 20 lines

```c
#define REWRITE_LINK_IMPLEMENTATION
#include "../rewrite_link.h"
extern int game_running(void); /* your frame loop; the game paces it */
int main(void) {
    rbl_config cfg; rbl_link* link = NULL; rbl_event ev[64];
    rbl_config_init(&cfg, "My Rewrite");               /* connects to 127.0.0.1:47800, retrying */
    if (rbl_link_guest(&cfg, &link) != RBL_OK) return 1;
    while (game_running()) {
        int i, n = rbl_link_poll(link, ev, 64);
        for (i = 0; i < n; i++) {
            if (ev[i].type == RBL_EV_CONNECTED) rbl_link_spawn(link, 1, "My Rewrite", "demo/cube", "Cube");
            if (ev[i].type == RBL_EV_CAMERA) {          /* the host's view, once per frame */
                rbl_pose pose; rbl_pose_identity(&pose, 1, rbl_now_us());
                pose.translation[1] = 1.0f;             /* metres, +Y up, in the host's world */
                rbl_link_send_poses(link, &pose, 1);
            }
        }
    }
    rbl_link_close(link);
}
```

Both run: `make` builds them as `build/host_example` and `build/guest_example`, with `examples/game_stub.c`
standing in for the game's frame loop. `examples/demo.c` is the longer one, the C twin of link-java's
`LinkDemo` (host or guest, `--frames`, `--orbit`, `--big-collision N`, `--seconds S`, `--port N`).

## The API

| | |
|---|---|
| `rbl_link_host(&cfg, &link)`, `rbl_link_guest(&cfg, &link)` | Create one side. `rbl_config_init(&cfg, "My Game")` fills in the defaults (port 47800, heartbeat 250 ms, timeout 2000 ms); a `heartbeat_ms` or `timeout_ms` of 0 also means the default. |
| `rbl_link_poll(link, events, cap)` | **Never blocks.** Does the handshake, reads both channels, sends heartbeats and at most `rbl_link_collision_burst(link)` collision chunks (32, 8 on a stock Linux; revision 9, below), checks the watchdog, and writes what happened into **your** array of `rbl_event`. Returns the count. Call it every frame. |
| `rbl_link_send_camera`, `rbl_link_send_poses`, `rbl_link_send_collision`, `rbl_link_send_frame` | State datagrams. `send_collision` copies the triangles and queues the chunks (paced, a newer snapshot replaces the queued one); the others send at once. `send_camera` returns the `seq` a guest quotes in `rbl_frame.camera_seq`. `send_poses` keeps each entity's times in order (revision 8, below). |
| `rbl_link_spawn`, `rbl_link_despawn`, `rbl_link_set_focus`, `rbl_link_announce_frames` | Control messages. |
| `rbl_link_disconnect(link, reason)`, `rbl_link_close(link)` | `bye`, half-close, drain (CONTRACT 6.1). `disconnect` does not block; `close` may block for up to about 250 ms, so call it at shutdown. |
| `rbl_link_is_connected`, `rbl_link_peer`, `rbl_link_focus`, `rbl_link_stats`, `rbl_link_control_port`, `rbl_link_udp_port` | Queries. `rbl_stats` has `malformed`, `stale`, `foreign`, `unknown_entity`, `spawn_ignored`, `send_dropped`, `datagrams_sent/received`, `lines_sent/received`, `dropped`, `pose_time_raised`; `foreign` counts datagrams read from another address or session (during a session the socket is connected to the peer, so the system drops other addresses' datagrams unread), and one of another protocol version counts as `malformed`. `rbl_link_udp_port` is the port of the current or next session: with `udp_port` 0 each session gets a new one. |
| `rbl_pixel_writer_create[_temp]`, `rbl_pixel_writer_write`, `rbl_link_announce_writer`, `rbl_pixel_writer_close` | The sending side of the pixel file: created exclusively with mode 0600, colour and optional linear depth, seqlock. On Windows the file must be on a local drive: `RBL_ERR_REFUSED` otherwise (also from `_temp` when the temp directory is not), and then announce no `frame_channel`. |
| `rbl_pixel_reader_open`, `rbl_pixel_reader_read_latest`, `rbl_pixel_reader_close` | The receiving side: every revision 5 check and the revision 8 Windows path rule (`rbl_pixel_path_allowed`), copies a slot into your buffers with the seqlock. Present frames with `read_latest`. Two raw calls copy without ordering: `read_frame`, for inspection and re-reading, and `read`, which is **not conformant** to contract section 9.6 (it cannot compare the datagram's size) and is kept only so that old programs build. |
| `rbl_wire_*`, `rbl_control_parse`, `rbl_control_format` | The codecs, public for tools and tests. |
| `cfg.token`, `cfg.endpoint_file`, `rbl_generate_token`, `rbl_token_equal`, `rbl_endpoint_write`, `rbl_endpoint_read`, `rbl_endpoint_remove` | Authentication, contract revision 6 (below). |
| `rbl_camera_look_at`, `rbl_pose_identity`, `rbl_quat_*` | Small helpers in the link's conventions (right-handed, +Y up, +Z front). |

All calls return `RBL_OK` (0) or a negative `rbl_status`; `rbl_strerror()` describes it.

### Events

`rbl_link_poll` fills `rbl_event`s: `RBL_EV_CONNECTED`, `LOST`, `HANDSHAKE_FAILED`, `CAMERA`, `POSES`, `COLLISION`
(a complete snapshot), `FRAME`, `SPAWN`, `DESPAWN`, `FOCUS`, `FRAME_CHANNEL`. Pointers inside an event (poses,
triangles, spawn and path strings) are valid **until the next `rbl_link_poll` or `rbl_link_close`**; copy what you
keep. If more is waiting than your array holds, the rest waits in the socket buffers for the next call, so pass
`RBL_MIN_EVENTS` (8) at least and preferably 64 or more.

### The pixel file

A guest renders, reads the image back, `rbl_pixel_writer_write()`s it (RGBA8 and, if the file was created with
depth, linear view depth in metres) and then sends the `Frame` datagram with `rbl_link_send_frame()`. A host
that gets `RBL_EV_FRAME_CHANNEL` opens the path with `rbl_pixel_reader_open()` and, on every `RBL_EV_FRAME`,
calls `rbl_pixel_reader_read_latest()` with the `rbl_frame` of the event. The reader skips the frame (before it
copies a pixel) when the datagram's width or height is 0 or above the file's, or when the slot header's is 0, above
the file's or not the datagram's; it does not require `slot == frame % slots`. (`rbl_pixel_reader_read()`, with only
the frame number and the slot, is kept so that existing programs still build; it cannot compare the datagram's size,
checks the slot header's against the file's alone and is **not conformant** to contract section 9.6. Frame 0 is always skipped.) The reader returns
`RBL_MISS_BUSY`, `OTHER_FRAME` or `OVERWRITTEN` when the writer got there first (skip the frame), and
`RBL_MISS_GONE` when the file shrank or positional I/O failed (drop the reader and cached image). Reprojection and compositing with
depth (CONTRACT 9.7) are the host engine's job; this library does not do them.

The writer sizes its file once and maps it (up to 16 slots of about 512 MiB each). On Unix the file is sparse: disk
space is taken when a page is first written, not when the file is created. If the disk or the temp file system is full
at that moment, the system cannot back the page and can end the writing process with `SIGBUS` inside
`rbl_pixel_writer_write`. Keep the temp directory on a file system with room for the file's size.

## Authentication: the token and the endpoint file (contract revision 8)

A host may require a token; a guest then has to send it in its `hello`. Without one, nothing changes. Two new
optional fields of `rbl_config` (both `NULL` after `rbl_config_init`):

- `token`: host, the token a guest must send; guest, the token it sends. 1 to 256 bytes of valid UTF-8 (anything
  else makes `rbl_link_host`/`rbl_link_guest` fail with `RBL_ERR_ARGS`). A host checks it before any other check of the
  handshake, in constant time, and answers a missing, wrong or overlong token with `bye` `"unauthorized"`; your side
  sees `RBL_EV_HANDSHAKE_FAILED` (the host's reason is exactly `unauthorized`).
- `endpoint_file`: a path. The **host** writes `{"control_port":N,"token":"..."}` there once its control port is bound
  (with the port it actually got), atomically and with mode 0600 from the moment the file exists, and removes it when
  you `rbl_link_close()` it; if no `token` is configured it makes one (32 bytes from the OS generator, 64 hex digits). If
  writing fails, `rbl_link_host` fails (the listener is closed, and the error never contains the token). The **guest**
  reads the file before **every** connection attempt, the first and each reconnect, and uses its port and token instead
  of `control_port` and `token`; if the file cannot be read (not there yet, refused) it makes no attempt and tries again
  after `reconnect_ms`, without an event.

The library copies `token` and `endpoint_file` while it creates the link, so your strings need not outlive the call to
`rbl_link_host`/`rbl_link_guest`. It never puts a token in an event, an error, a `bye` or a log line, and wipes its copy
when the link is closed. A parsed `hello` (`rbl_control_parse`) keeps the whole token the peer sent, of any length, in
`u.hello.token` with `u.hello.has_token`; compare it only with `rbl_token_equal()`, which says "different" above 256
bytes, so a 257-byte token that begins with a 256-byte one is not equal to it.

```c
/* host */  rbl_config_init(&cfg, "My Game"); cfg.control_port = 0; cfg.endpoint_file = "/run/user/1000/rewrite-link/my-game.json";
/* guest */ rbl_config_init(&cfg, "My Rewrite"); cfg.endpoint_file = "/run/user/1000/rewrite-link/my-game.json";
```

Helpers, public for tools and tests: `rbl_generate_token(char out[65])`, `rbl_token_equal(a, alen, b, blen)` (the contract's
constant-time method), `rbl_endpoint_write(path, port, token)`, `rbl_endpoint_read(path, &port, token_out[257])` (a regular
file, checked before it is opened; on Unix mode `& 077` must be 0 and, from revision 8, the file must belong to the effective
user; at most 4096 bytes; strict control line JSON) and
`rbl_endpoint_remove(path)`. The random bytes come from `getrandom` on Linux (`/dev/urandom` if it is missing),
`arc4random_buf` on macOS and the BSDs and `BCryptGenRandom` on Windows; if the generator fails the call fails, there is
no weaker fallback.

What this protects: the token keeps out other users of the machine and any process that cannot read the endpoint file,
and a process that squats the control port before the host (the host's bind fails, so it writes no file). It does **not**
protect against processes running as the same user, or against an administrator; it authenticates the guest to the host
only, and encrypts nothing. Contract section 6.2 has the full threat model and the recommended places for the file.
On Windows the file has no mode bits: put it under `%LOCALAPPDATA%` and the per-user ACL of that directory does the work.

## Contract revision 9

Revision 9 (section 9.5) sizes the collision burst to the receive buffer: a poll sends at most
`rbl_collision_burst(granted)` collision datagrams, `granted / 49152` from 1 to 32, where `granted` is what `getsockopt(SO_RCVBUF)`
reports for the link's own UDP socket after the request for 4 MiB (8 if it cannot be read).
`rbl_link_collision_burst(link)` returns the link's value, which is recomputed when a new session opens a new socket. A
stock Linux grants 425984 (`net.core.rmem_max` 212992, reported twice), so the burst is 8 there; macOS and Windows grant
the 4 MiB and keep 32. Before, the header divided by 12000 and kept 32 on a stock Linux, where 26 full chunks fill the
buffer, so a 400-chunk snapshot never completed (`review_a_400_chunk_collision_snapshot_completes` failed there). Nothing
on the wire changed.

## Contract revision 8

All nine rules are implemented, each with tests in `tests/test_link.c` that fail against the header before the rule
(checked by building them against the earlier commit), and the shared vectors of revision 8 pass with no known
disagreement. Where a test cannot fail before the rule, that is said below.

- **Candidates** (section 2): while no session is live, a host holds at most 4 connections that have not delivered a
  complete first line. The first whose first line is an acceptable `hello` becomes the session and the others are
  answered `busy`; a refused first line closes that one only (`RBL_EV_HANDSHAKE_FAILED`); a new connection that finds
  4 closes the oldest with a `bye` of its own reason (no event), also one that has sent part of a line. A candidate
  nothing displaces has the host's `timeout_ms` for its first line. Held candidates are read oldest first, before new
  ones are accepted, and a new one is read as soon as it is accepted. `busy` is answered only while a session is live.
- **Bounds per poll** (sections 2, 6.1): at most 8 connections accepted per poll (the listen backlog is 128), at most 16
  closing sockets (one more closes the oldest at once), at most 1024 datagrams read per poll with a session and 64
  without.
- **Connected UDP socket** (section 2): during a session the UDP socket is connected to the peer's address and sends
  with `send`; it is never disconnected. With `udp_port` 0 a new socket on a new port replaces it when the session
  ends, and the next `hello` announces that port; a fixed port is connected again to the next peer. An
  unreachable-port error is a lost datagram (that test cannot fail before the rule, which had no connected socket).
- **Pose order** (sections 5, 7, 8, 9.4): `rbl_link_send_poses` never sends an entity a `time_us` lower than the last
  one it sent it; such a pose goes out with the last time plus 1 us and is counted in `pose_time_raised`. A pose with
  `RBL_POSE_TELEPORT`, and the first pose after a `spawn` of the entity, start its order again, on both sides: a
  receiver uses a teleport whatever its time, and a spawn of a live entity forgets its last pose time.
- **Windows pixel paths** (section 9.6, item 5): before any file call the reader accepts only `X:\...`, `X:/...` and
  `\\?\X:\...` whose last component is not a device name, then refuses a drive that `GetDriveType` does not call
  fixed or a RAM disk, and a handle whose final path is on a share. The writer applies the same rule, so a sender
  whose temp directory is not local gets `RBL_ERR_REFUSED` and has no pixel channel.
- **Numbers** (section 8, point 9): a number literal anywhere in a line is a protocol error exactly when its correctly
  rounded double is not finite: the significant digits are compared with those of 2^1024 - 2^970.
- **A side that was not running** (sections 6, 7): when more than a timeout passed since the previous poll, the
  watchdog, a candidate's wait for its first line and a guest's wait for the host's `hello` start again at this
  poll. A shorter gap counts as before (its test is a guard and passes before the rule too).
- **Who owns the files** (sections 6.2, 9.6): the endpoint file reader refuses, on Unix, a file that does not belong
  to the effective user. The pixel writer already created its file with mode 0600 (its test passes before too).
- **Error texts and peer text** (sections 6.2, 8): the reason of a `bye` sent for a refused line, and the event text,
  name the rule and the field only ("heartbeat_ms outside 10 to 10000"), never a value from the line. The peer's
  `game`, a `spawn` name and its `bye` reason reach the application with bytes below 0x20 and 0x7F as spaces; the
  `reason` of an `input` is not handed to the application at all.

## Contract revision 5

All of it is implemented, and every rule below has a test except the request for a 4 MiB UDP receive buffer (the
system may grant less, and no test can observe the request). Some of the tests were also run against copies of the
header with the rule removed, to check that they notice: among them the length check before each read and the same
device and inode check of the pixel reader.

- paced collision, at most 32 chunks per `rbl_link_poll`, a newer snapshot replaces queued chunks; a 4 MiB
  UDP receive buffer is requested;
- a new `frame_channel` requires a new pixel reader and cleared cached pixels; datagrams are accepted only from `127.0.0.1:<peer port>`;
- poses only for spawned entities, at most 1024 live ones (`unknown_entity`, `spawn_ignored`);
- `heartbeat_ms` 10 to 10000: out of range in a `hello` is a handshake error, in your own config it is clamped;
- the pixel file reader: an absolute path to a regular file (not a symlink, FIFO, device or directory; checked
  before and after opening with `O_NONBLOCK`, same device and inode), width and height at most 16384, at most 2^26
  pixels, `stride == width * 4`, checked 64-bit arithmetic for every size, a length check before reading, plus bounded positional I/O on Unix (revision 7)
  **before every read**; the writer: created with `O_CREAT | O_EXCL` (`CREATE_NEW`), never resized or truncated,
  the same limits, deleted at the end;
- the control channel reads lines of at most 65536 bytes, strict UTF-8, and a JSON reader that accepts what Rust's
  `serde_json` accepts (the corpus of link-java's tests is in `tests/test_link.c`) except a `\u0000` escape,
  which is a protocol error in any string of the line (a value, a key, an unknown field, a value that a later
  duplicate key overrides); a string you pass in ends at its first NUL, so nothing with one is ever sent;
- a collision snapshot has at most 4096 chunks (`RBL_MAX_COLLISION_CHUNKS`, 925696 triangles, 32 MiB): a datagram
  with a larger `chunk_count` is malformed, and `rbl_link_send_collision()` returns `RBL_ERR_TOO_BIG` for a snapshot
  that needs more, before it copies or allocates anything;
- after `bye`: half-close, drain for at most 200 ms, close; a received `bye` wins over the reset that follows it.

Choices that the contract leaves open, made here:

- a receiver drops a collision snapshot of more than `cfg.max_collision_triangles` and counts it in `malformed`; the
  default is the contract's limit, 925696 triangles (a configured value above it is clamped to it, since no more can
  arrive); you may lower it;
- a `hello` with `udp_port` 0 is rejected, as the Rust and Java implementations do;
- (revision 8) a candidate closed with `busy` or to make room gives no event; a refused or timed-out one gives
  `RBL_EV_HANDSHAKE_FAILED`; the sender follows the pose times of at most 1024 entities at a time (as many as a peer
  keeps), and a pose of one more is sent as given;
- one line goes to `stderr` per session when a peer overflows the entity table (the Rust and Java ones do too).

## Embedding it in a game plugin

SKSE (Skyrim) and F4SE (Fallout 4) plugins are native DLLs that the script extender's loader brings into the game
process, and they are normally written in C++; the same goes for other native plugins (ScriptHookV scripts,
Unreal modules). This is what I know of that and what follows from it for this library; **I have not built or
run it inside any of them.**

1. Put the implementation in a `.cpp` (or `.c`) file of its own: `#define REWRITE_LINK_IMPLEMENTATION`, then
   `#include "rewrite_link.h"`, with nothing included before them and no other code in the file, as `examples/impl.c`
   does. The implementation defines POSIX feature macros (`_POSIX_C_SOURCE`, `_FILE_OFFSET_BITS`, ...) that must come
   before the first system header and stay in force for the rest of that file. Everywhere else include the header
   plainly. (The header compiles as C++; the checks here used clang++ on macOS.)
2. Link `ws2_32` and `bcrypt` (MSVC picks them up from the `#pragma comment` in the header; MinGW needs
   `-lws2_32 -lbcrypt`). The library calls `WSAStartup` and `WSACleanup` itself for each link, which Windows
   counts, so it does not disturb a game that uses Winsock too.
3. Create the link where your plugin has finished loading, not in `DllMain` or while the loader lock is held, and
   call `rbl_link_poll` from the code that runs once per frame (a hook on the game's main loop or an update
   callback, whatever the framework gives you). The library starts no thread of its own; `rbl_link_poll` never
   blocks, and a game that stops calling it looks frozen to its peer, which is what the heartbeat is for. If you
   poll from a thread of your own instead, lock around every call: a link is not thread safe.
4. Send `rbl_link_send_camera` once per rendered frame, with the camera the game will actually present, and
   `rbl_link_send_poses` for entities you have `rbl_link_spawn`ed. Convert the game's coordinates to the link's
   (right-handed, +Y up, +Z front, metres) at that boundary, as CONTRACT.md section 4 describes, and write the
   mapping down per game.
5. Call `rbl_link_close` when the game shuts down (it may block for up to about 250 ms), not from a per-frame path.

A plugin is usually 64-bit; 32-bit x86 is not a target (a 64-bit atomic load on a read-only mapping may compile to
`cmpxchg8b` there, which faults).

## Build and test

```
make            # build/demo, build/host_example, build/guest_example, build/test_link, build/test_vectors, build/interop_peer   (macOS, Linux)
make test       # the unit tests and the shared test vectors
make asan       # the same under -fsanitize=address,undefined
make cxx        # the header, with its implementation, as C++11
cmake -S . -B build && cmake --build build && ctest --test-dir build      # also Windows (MSVC)
```

`tests/test_link.c` has the layout offsets, the worked example of CONTRACT.md section 11 byte for byte, the
datagram codecs, a fuzz of malformed datagrams (20000 random and 20000 mutated, plus every prefix of every valid
one; and 30000 junk datagrams at a live host), a fuzz of 100000 mutated control lines, the JSON corpus, live
sessions over loopback (handshake, state flow, bye, busy, rejected hellos, the watchdog, reconnecting, foreign
addresses, small event arrays, the allocation count), every revision 5 case, the token (the comparison, the generator, the
endpoint file's round trip, permissions and replacement, a live host that writes and removes its file, a guest that
reads it again for each attempt, secrecy of both tokens in every reason and error), and the seqlock under contention
(a writer thread lapping a two-slot file against a reader thread; it also shows that the same copy without the
lock check does tear).

## Shared test vectors

`tests/vectors/link/` holds test vectors for the link protocol that all four implementations (Rust in
rewrite-bridge, `link-java`, this one, `link-cs`) run in their own test suites: control lines to decode, ignore,
reject or encode, UDP datagrams as hex, pixel files to open, read and write, and scripted sessions over real
sockets against one side of the link, and endpoint files (revision 6). They are derived from `docs/CONTRACT.md` alone, with an encoder of their own,
so a vector that this implementation fails is a place where it disagrees with the contract. The directory is a
copy of rewrite-bridge's `tests/vectors/link/` (without `gen.py`); `README.md` and `GAPS.md` in it describe the
formats and what the contract leaves open. Do not edit the copy.

`tests/test_vectors.c` runs them (`make test`, `make asan`, or `ctest -R vectors`; about a minute, most of it
sessions that wait on timers). It checks every file against `SHA256SUMS`, and `SHA256SUMS` itself against the
constant `VECTORS_DIGEST` in the source, so the vectors can only change together with a deliberate edit of that
constant. Vectors this implementation is known to fail are listed with the reason in `KNOWN_DISAGREEMENTS` at the
top of the file: they are reported but do not fail the run, and one that starts passing does. The runner finds the
vectors in `$RBL_VECTORS_DIR`, else `tests/vectors/link` (also `../tests/vectors/link`) relative to the working
directory; `RBL_VECTORS_SKIP_LARGE=1` skips the cases that need a sparse file of up to 1 GiB.

To update the copy, run `scripts/sync-link-vectors.sh <path of this repository>` in the rewrite-bridge repository.
It copies the directory, keeps the `tests/vectors/link/** -text` line in `.gitattributes` (the files must stay byte
for byte), and prints `VECTORS_DIGEST = <hex>`: paste the hex into `tests/test_vectors.c`, run `make test`, and
revisit `KNOWN_DISAGREEMENTS`.

## Interop

`tests/interop_peer.c` is this implementation's side of rewrite-bridge's cross-language interop matrix
(`tests/interop/README.md` there): one process plays the host or the guest of a scripted session (handshake, spawn
and focus, five lock-step rounds of camera, poses, collision and frames through a real pixel file with depth,
despawn, bye) and prints a result line the driver there judges.

```
make build/interop_peer
build/interop_peer host  --port 47810 --label c &
build/interop_peer guest --port 47810 --label c
```

With `--endpoint FILE` (revision 6) the host makes a token and writes `FILE` (use `--port 0`) and the guest reads it;
`--expect-unauthorized` (host) and `--wrong-token` (guest) run the mode in which the guest's token is wrong and the host must
refuse it. The peer never prints a token.

The last line on stdout is `RBL-INTEROP-RESULT {json}`; the exit status is 0 if every check passed, 1 if one failed,
2 for a bad command line. rewrite-bridge's `tests/interop/run.sh` starts it with `RBL_PEER_C="build/interop_peer"`
(or builds it with `make build/interop_peer` for you when you pass `--build`).

`tests/interop.sh` runs the demo against the Rust `fake_host` / `fake_guest` examples and link-java's `LinkDemo`,
in both roles, each pair twice: with the guest rendering a 320x240 frame with a depth plane for every camera, and
with the host sending a 400-chunk (90400 triangles) collision snapshot every second. It checks that the session
forms, spawn, poses, cameras, the focus request and grant, frames (the Rust host reprojects them with the depth
test; the C and Java hosts read them and check the depth), the whole snapshot, and that nothing was malformed,
foreign or from an unknown entity, and that the session ended with a `bye`.

```
RBL_DEMO=build/demo \
RBL_FAKE_HOST=path/to/rewrite-bridge/target/release/examples/fake_host \
RBL_FAKE_GUEST=path/to/rewrite-bridge/target/release/examples/fake_guest \
RBL_JAVA_CP=path/to/link-java/build/classes/java/main \
tests/interop.sh
```

## Notes and limits

- Developed on macOS (arm64, clang). On `windows-latest` the CI workflow configures the project with CMake for MSVC (x64),
  builds it in Release (the library, the demo, the examples, the interop peer and the test programs) and runs `ctest`: the unit
  tests (a host and a guest in one process over loopback), the shared protocol vectors, and the header compiled as C++. The
  run on `main` of 2026-11-04 passed all three. That includes the Windows code (Winsock, `MapViewOfFile`, the MSVC atomics) and
  the revision 6 Windows code (`BCryptGenRandom`, `CreateFileW` with `CREATE_NEW`, `MoveFileExW`, `GetFileType`); `bcrypt` is
  linked by the CMake target and by the `#pragma comment` for MSVC. A few vector cases skip themselves on Windows (file modes,
  symlinks, a pixel file shortened while mapped). **Never run on Windows:** the two-process demo (`tests/interop.sh`, which CI
  runs on Linux and macOS only), the cross-language interop, a game process, and Wine. On `ubuntu-latest` the CI workflow
  runs `make`, `make test`, `make asan`, `make cxx` and `tests/interop.sh c` with the runner's `cc`, which is GCC; GCC
  and MinGW on Windows have not been tried.
- Winsock: each link calls `WSAStartup` and, when it is closed, `WSACleanup`; Windows counts them. If your own code uses sockets, hold your own `WSAStartup`
  reference (any game that uses Winsock does), or the last `rbl_link_close()` shuts Winsock down under your sockets.
- Big-endian hosts: the datagram and JSON codecs are byte-order clean; the pixel file path swaps the lock word and
  depth floats but has not been run.
- Paths are UTF-8 on every platform. On Windows every path argument and result (`endpoint_file`, pixel file paths,
  `rbl_temp_dir`, `rbl_pixel_writer_path`, the `frame_channel` path) is UTF-8, and the library converts it for the
  wide (`W`) Windows calls; a path in the ANSI code page (as `getenv` returns it) is not one.
- Strings that you pass in must be UTF-8 (invalid sequences are replaced by U+FFFD). The configured `game`
  is copied at a UTF-8 boundary using at most 255 bytes; a peer's displayed game name uses at most 127.
  Disconnect and reported failure `reason` strings use at most 199 bytes, also cut at a UTF-8 boundary.
  These fixed-capacity C API strings are truncated before serialization. They are not rejections of an
  oversized control line; the 65536-byte encoded control-line limit still applies to every queued message.

### Control string differences

| Input | C | Rust, C# and Java |
|---|---|---|
| Configured `game` | Truncated to at most 255 UTF-8 bytes | Retained; a hello exceeding the encoded control-line limit is refused locally |
| Disconnect `reason` | Truncated to at most 199 UTF-8 bytes | Retained; a bye exceeding the encoded control-line limit is refused locally |
| Failed internal hello queue | Handshake fails and the rejected line is not counted | Handshake fails and the rejected line is not counted |
