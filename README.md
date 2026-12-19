# ratterm

A crossterm-style terminal I/O library for [Rattle](https://github.com/anthropics/rattle),
written as one portable-in-spirit, dependency-free file: [`src/ratterm.rt`](src/ratterm.rt).

- Raw mode with RAII restore, alternate screen, cursor commands, clearing and scrolling
- ANSI, 256-colour and 24-bit truecolor styles, 32 SGR attributes, underline colour, `Colors`, `ContentStyle`, styled printing
- Synchronized updates, bracketed paste, focus events, mouse capture (SGR + legacy X10), Kitty keyboard enhancement flags, line-wrap toggles, title, `SetSize`, OSC 52 clipboard copy
- Buffered `Command` encoding straight into a `Vec<u8>`, plus single-batch `execute` through direct Linux `write`
- A non-blocking / timeout-capable `EventReader` with UTF-8 keys, legacy/SS3/CSI/Kitty CSI-u/modifyOtherKeys decoding, SGR/X10/rxvt mouse, paste, focus and `SIGWINCH` resize events
- `DirectionInput` game-input helper: held WASD/arrow state with true diagonals on key-release terminals and repeat/chord handling on legacy terminals
- `TerminalSession` RAII setup/teardown for raw mode, alternate screen, mouse capture, keyboard enhancement flags, cursor visibility and title
- `Canvas` + `Screen` diff renderer: truecolor styled cells, only changed cells emitted, cached SGR state, synchronized-update framing, resize/invalidate handling
- Low-level Kitty graphics protocol helpers (`KittyPlacement`, `queue_kitty_image`, `queue_kitty_delete`, `kitty_graphics_available`) for raw RGB/RGBA images
- Window size (cells + pixel dimensions), tty detection, cursor position query
- Interactive demo and built-in parser/encoder/input-state/Canvas/Screen/Kitty self-test

Use it by copying `src/ratterm.rt` into your crate's `src/` folder and adding `mod ratterm;`.

![ratterm event inspector demo](assets/demo.gif)

## Quick start

```rust
#![dialect(Rust)]
mod ratterm;

use std::io;
use std::time::Duration;
use ratterm::*;

fn main() -> io::Result<()> {
    let mut reader = EventReader::new()?; // SIGWINCH signalfd first
    let mut raw = RawMode::enable()?;

    execute(&[
        Command::EnterAlternateScreen,
        Command::EnableMouseCapture,
        Command::EnableBracketedPaste,
        Command::EnableFocusChange,
        Command::PushKeyboardEnhancementFlags(
            KeyboardEnhancementFlags::DISAMBIGUATE_ESCAPE_CODES
                | KeyboardEnhancementFlags::REPORT_EVENT_TYPES,
        ),
        Command::Hide,
        Command::BeginSynchronizedUpdate,
        Command::MoveTo(2, 2),
        Command::PrintStyled(styled(
            "hello from ratterm",
            Style::new().fg(Color::Rgb(255, 216, 107)).bold(),
        )),
        Command::EndSynchronizedUpdate,
    ])?;

    loop {
        if !reader.poll(Some(Duration::from_millis(100)))? {
            continue;
        }
        match reader.read_timeout(Duration::from_millis(20))? {
            Some(Event::Key(key))
                if key.code == KeyCode::Char('q')
                    || (key.code == KeyCode::Char('c')
                        && key.modifiers.contains(KeyModifiers::CONTROL)) =>
            {
                break;
            }
            Some(Event::Resize(columns, rows)) => {
                // redraw
                let _ = (columns, rows);
            }
            Some(_) => {}
            None => {}
        }
    }

    execute(&[
        Command::PopKeyboardEnhancementFlags,
        Command::DisableFocusChange,
        Command::DisableBracketedPaste,
        Command::DisableMouseCapture,
        Command::Show,
        Command::LeaveAlternateScreen,
    ])?;
    raw.restore()?;
    Ok(())
}
```

The demo in [`src/main.rt`](src/main.rt) is a complete interactive event inspector:

```sh
rattle-run --release .
rattle-run --release --build-only -o /tmp/ratterm.bin . && RATTERM_SELFTEST=1 /tmp/ratterm.bin
```

## Build note: raw mode needs an unproved build

Rattle's `std::os::linux` exposes `ioctl_tcgets` only for the `TCGETS` request, and its
contract rejects `TCSETS`. `RawMode` therefore sends `TCSETS` through the same wrapper, which
means:

```sh
rattle-run --release .          # works; prints "this build checks no proof"
rattle-run --proved --release . # rejected at the TCSETS ioctl contract
```

Everything else in `ratterm` is ordinary Rust-dialect Rattle code. Once Rattle's std exposes a
proof-compatible `tcsetattr` / `TCSETS` wrapper, only `termios_set` needs to change and the
library can be verified under `--proved`.

Target: x86-64 Linux terminals with ANSI/VT escape support.

## Crossterm parity

| Area | crossterm | ratterm |
|---|---|---|
| Raw mode / session | `terminal::enable_raw_mode` / `disable_raw_mode` | `RawMode::enable()` RAII guard, `restore()`, `is_active()`; `TerminalSession::enter(TerminalOptions::new()...)` sets up and restores screen/mouse/flags/cursor/title |
| Frame rendering | none (caller queues cells/commands) | `Canvas` styled cell grid + `Screen` diff encoder with cached SGR and synchronized updates |
| Kitty graphics | helper via separate feature/crate | `KittyPlacement`, `queue_kitty_image` (raw RGB/RGBA, chunked base64), `queue_kitty_delete`, `kitty_graphics_available()` |
| TTY check / raw check | `tty::is_tty`, `terminal::is_raw_mode_enabled` | `is_tty(fd)`, `is_raw_mode_enabled()` |
| Terminal size | `terminal::size`, `terminal::window_size` (+ pixel dims) | `terminal_size()`, `window_size()` with `WindowSize` |
| Alternate screen | `EnterAlternateScreen`, `LeaveAlternateScreen` | same `Command` variants |
| Cursor | `MoveTo`, `MoveToColumn`, `MoveToRow`, `MoveUp/Down/Left/Right`, `MoveToNextLine/PreviousLine`, `SavePosition`, `RestorePosition`, `Hide`, `Show`, blinking, `cursor::position` | all as `Command` variants + `cursor_position()` |
| Clearing / scrolling | `Clear(All, Purge, FromCursorDown, FromCursorUp, CurrentLine, UntilNewLine)`, `ScrollUp`, `ScrollDown` | same via `ClearType` + `Command` |
| Resize / title | `SetSize(cols, rows)`, `SetTitle` | `Command::SetSize`, `Command::SetTitle` (strips ESC/BEL) |
| Synchronized update | `BeginSynchronizedUpdate`, `EndSynchronizedUpdate` | same `Command` variants |
| Colours | ANSI (17 + Reset), `AnsiValue(u8)`, RGB; `SetForegroundColor`, `SetBackgroundColor`, `SetUnderlineColor`, `SetColors`, `ResetColor` | `Color`, all five `Command` variants and reset semantics (`39;49;59`) |
| Attributes / styles | 32 SGR attributes + `Attributes` bitset, `SetAttribute`, `SetAttributes`, `ContentStyle`, `SetStyle`, `PrintStyledContent` | `Attribute`, `Attributes`, `Style`, `ContentStyle`, `Command::SetStyle`, `Command::PrintStyled`, `styled()` |
| Printing | `Print`, `PrintStyledContent`, `Stylize` methods | `Command::Print`, `Command::PrintChar`, `Command::PrintStyled`, `styled(text, style)` |
| Screen modes | mouse capture, focus change, bracketed paste, line wrap, keyboard enhancement flags push/pop | same `Command` variants |
| Clipboard (optional `osc52`) | `CopyToClipboard` | `Command::CopyToClipboard(String, ClipboardTarget)` (base64 built in) |
| Event polling | global `event::poll` / `read` / `EventStream` | stateful `EventReader::{poll, read, read_timeout, try_read}` |
| Keys | legacy, SS3, CSI modifiers, Kitty CSI-u, key kinds + lock/keypad state, UTF-8, Alt/Ctrl/Shift | decoded with the same modifier/kind/state model |
| Mouse | SGR + legacy X10, down/up/drag/moved/wheel/modifiers | SGR + X10 + rxvt, same event kinds |
| Focus / paste / resize | `FocusGained`, `FocusLost`, `Paste`, `Resize` | same events; paste is streamed across chunks; `SIGWINCH` signalfd |
| Held movement (game layer) | Not in crossterm; Termforge provides `DirectionInput` | `DirectionInput` + `Direction`: independent holds + releases on Kitty terminals, repeat/chord diagonal fallback on legacy terminals, clean direction changes |
| Cursor position query | `cursor::position()` | `cursor_position()` (requires raw mode; call before `EventReader` reads) |
| Command API | `Command` trait + `queue!` / `execute!` macros | `Command` enum + `queue(&mut Vec<u8>, &Command)` and `execute(&[Command])` |

### Deliberate API differences

- **No global state.** Raw mode is an RAII value and events live in an explicit `EventReader`;
  there is no global raw-mode flag or global event queue. This matches Rattle's explicit style
  and makes tests deterministic.
- **No async `EventStream`.** Rattle's single-crate dialect here has no async runtime; use
  `poll` / `read_timeout` / `try_read` from a render loop or thread.
- **No Windows/WinAPI or `use-dev-tty` backend.** Reads use stdin (fd 0), writes use stdout
  (fd 1), sizing queries stdout then stdin.
- **Batch API rather than macros.** `queue` appends to a caller-owned byte buffer;
  `execute` encodes a slice once and writes it in one direct syscall loop. Avoids `fmt`
  machinery and per-command allocations.
- **`SetTitle` sanitizes** ESC and BEL so user text cannot inject control sequences.

## Buffered screen rendering

```rust
let mut screen = Screen::new(80, 24);
let mut canvas = Canvas::new(80, 24);
canvas.clear(Cell::colored(' ', Color::Reset, Color::Rgb(12, 10, 30), false));
canvas.print(2, 1, "ratterm", Style::new().fg(Color::Rgb(255, 209, 102)).bold());
canvas.put_colored(4, 4, '█', Color::Rgb(111, 231, 210), Color::Reset, true);
// Only changed cells are written; unchanged frames emit 0 bytes.
let bytes = screen.present(&canvas)?;
```

`Screen::encode(&canvas, &mut buffer)` is available when the caller wants to
batch terminal output without `present`'s per-call buffer; encode writes ANSI
directly into the provided buffer (no intermediate command objects),
`Screen::invalidate()` forces a clear/full redraw after an external screen
change, and `Canvas::resize(width, height)` resizes/reallocates the cell grid
for live terminal resizes (the next `Screen` frame clears and redraws at the new
dimensions automatically). `EventReader` rounds poll timeouts up to the next
millisecond to avoid early-wake frame pacing jitter.

## Held directional input

`DirectionInput` mirrors Termforge's game-input layer:

```rust
let mut movement = DirectionInput::new();
// In the event loop (legacy = terminal does not report key releases yet):
movement.press(key.code, key.kind == KeyEventKind::Repeat, !reliable_release);
// On KeyEventKind::Release (a Kitty-protocol terminal has just proven it reports these):
reliable_release = true;
movement.release(key.code);
// Once per tick:
let (dx, dy) = movement.axes(dt, reliable_release, true);
```

It handles multi-key diagonals, opposite-key replacement, no ghost holds after
direction changes, and legacy terminals where only auto-repeat presses arrive.
See [`termpire-rattle`](https://github.com/KakiGit/termpire-rattle) for a game
using it alongside mouse click/drag movement and mode-based key handling.

## Performance notes

- `queue` encodes ANSI directly into the destination `Vec<u8>` without building an
  intermediate `String`.
- `execute` allocates one buffer for the batch and writes directly with `linux::write`, looping
  only on short writes; `flush` writes a pre-built frame buffer as-is.
- The demo reuses one frame buffer, wraps each frame in synchronized-update markers, and
  redraws on a 120 ms event wait rather than spinning.
- `EventReader` performs one `poll` for stdin and the `SIGWINCH` signalfd together, reads up to
  512 bytes per syscall, and parses buffered bytes incrementally (including byte-wise split
  UTF-8 and bracketed paste).

## License

MIT
