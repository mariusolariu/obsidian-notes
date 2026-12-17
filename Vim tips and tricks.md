

### Deleting

—

dt<char> — delete up to (not including) the character
df<char> — delete through (including) the character

### Navigation
—
The following two target only line/file jumps, not movements within the same line like IntelliJ does:
Ctrl-O — jump to previous position (older positions) 
Ctrl-I — jump to next position (newer positions in the stack)

### Registers
—
Here are the registers you use without knowing it, plus the ones you probably don’t.

- **Unnamed register ""**: the default. Every y, d, and c writes here, and a plain p reads from it. This is why a later delete overwrites what you yanked.
- **Named registers "a–"z**: prefix the command with " and a letter. "ayy yanks the current line into a, and "ap pastes from a.
- **Appending with uppercase**: "Ayy adds the line to whatever is already in a rather than replacing it.
- **Yank register "0**: holds your last yank, even after you’ve deleted something since.
- **Delete registers "1–"9**: deletes of a whole line or more shift into these, newest in "1. Small deletes within a line go to "- instead.
- **Black hole "_**: "_dd deletes a line without storing it anywhere, so your yank survives.
- **System clipboard "+**: "+y and "+p use the macOS clipboard, if your vim build has clipboard support.

• • **:registers**: shows what every register currently holds.