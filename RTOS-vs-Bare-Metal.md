## Blocking / non-blocking modes
The library allows two mode of operation:

- **Blocking mode**. In this mode the read and write methods blocks the main thread until a reply from the slave is received or the timeout expires.
- **Non-blocking mode**. In this mode the read and write methods returns immediatly allowing the main trhead keep doing other things. Developers are the responsible of manage the state machine of the communications and implement their own timeout.

In case of need the non-blocking mode, it is highly recommended to use the blocking mode implementation as reference.
