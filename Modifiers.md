# Modifiers
Modifiers allow you to customize the song generation process directly within the Song comment line in your .ass file, overriding default behavior or database values without editing the Google Sheet.

## Syntax
Modifiers are embedded within the Text field of the Song comment line using an override block format: `{\lyricsmodify(Modifier1,Arg1,Arg2;Modifier2,Arg1,...)}Song Title.`

- The entire modifier string starts with `{\lyricsmodify(` and ends with `)}`.
- Multiple modifiers are separated by a semicolon (`;`).
- Arguments within a single modifier are separated by a comma (`,`).
- The first argument for every modifier is its **Name** (case-insensitive).
- The second argument is usually a **Line Range Specifier**.
- Subsequent arguments depend on the specific modifier.
**Example**:

```ass
Comment: 0,1:03:18.95,1:03:18.95,Song,,0,0,0,,{\lyricsmodify(Discard,17-;Dupe,1-2,0:01:23.69)}Diamond
```
This line applies two modifiers to the song "Diamond":

`Discard`: Affects lines `17` onwards.
`Dupe`: Affects lines `1` through `2`, with an additional time argument.

## Argument Types
- **Modifier Name**: Case-insensitive name (e.g., `Discard`, `Dupe`, `Offset`).
- **Line Range Specifier**: Defines which lines the modifier applies to.
    - Single line: `1`, `15`
    - Range of lines: `1-3`, `4-15`
    - Range to end: `3-`, `16-` (applies from the start line to the end of the song)
    - All/No lines/Not Applicable: `-` (Used for modifiers affecting the whole song, like `Title`, or those not needing a line scope).
- **Timedelta Specifier**: Represents a duration or offset.
    - Format: `H:MM:SS.cs` (e.g., `0:01:00.13`).
    - Can be negative: `-0:00:05.50`.
- **Other**: Some modifiers take specific argument types like Actor names or Breakpoints.
## Simple Modifiers
| Modifier | Additional Args | Description |
| --- | --- | --- |
| `Discard` | 1 (Line Range) | Removes the specified lyric lines entirely from the output. If line 1 is discarded, the effective start time of the song shifts to the start time of the first non-discarded line. |
| `Offset` | 2 (Line Range, Timedelta) | Shifts the timing of specified lines by the `Timedelta`. Positive values delay the lines, negative values make them earlier. If `Line Range` is `-`, the title card is offset backwards by the `Timedelta` (use negative `Timedelta` to move title card forward).
| `Secondary` | 1 (Line Range) | Forces the specified Romaji and English lines to use the "secondary" vertical position (typically higher on the screen, e.g., `(960,65)` for Romaji, `(960,120)` for English). |
| `Trim` | 2 (Line Range, Timedelta) | Shortens the duration of the last syllable of the specified lines by the `Timedelta`. This affects both the line's overall end time and the `\k` duration of the final syllable. Use a negative `Timedelta` to extend the last syllable. |
| `Dupe` | 2 (Line Range, Timedelta) | Duplicates the specified lines. The duplicated lines are inserted immediately after the original(s) and are offset forward in time by the `Timedelta`. Duplication happens after other modifiers are applied to the original line. It's a deep copy. |

## Complex Modifiers
### `Style`

- **Arguments**: `Line Range`, `Arg3`, `[Arg4, ...]`
- **Description**: Overrides the Actor (and thus, the style/color) for specified lines or parts of lines.
    - Whole Line Override: If only `Arg3` is provided, it's treated as an `Actor` name, and the entire specified line(s) will be assigned to that actor.
```ass
{\lyricsmodify(Style,-,ren)}Primary 
```
_(Sets the actor to `ren` for all lines of the song "Primary")_
    - Intra-line Override: If `Arg3`, `Arg4`, etc., are provided, they must be in the format `Breakpoint:Actor`. `Breakpoint` is the 1-based index of the _syllable_ within the line where the `Actor` style should begin. The style applies until the next breakpoint or the end of the line. Breakpoints must be unique within the modifier call for a given line range.
```ass
{\lyricsmodify(Style,5,1:kasumi;7:shizuku)}Eutopia
```
_(For line 5 of "Eutopia": Syllables 1-6 use actor `kasumi`, syllables 7+ use actor `shizuku`)_

### `Karaoke` (WIP)

Work in progress.
### `Title`

- **Arguments**: `-`, `Romaji Title`, [English Title]`
- **Description**: Overrides the song titles fetched from the database for this specific instance. Always uses `-` for the line range. Provide the desired Romaji title. The English title is optional.
```ass
{\lyricsmodify(Title,-,Watashi no Symphony ~Starlines Ver.~,My Symphony ~Starlines Ver.~)}Watashi no Symphony
```
_(Uses "Watashi no Symphony" to look up the song data, but outputs the title card with the specified Starlines Ver. titles)_
### `Artist`

- **Arguments**: `-`, `Artist1`, `[Artist2, ...]`
- **Description**: Overrides the artist(s) fetched from the database _for this specific instance_. Always uses `-` for the line range. Provide one or more artist names.
```ass
{\lyricsmodify(Artist,-,Hazuki Ren)}Primary
```
_(Uses "Primary" to look up song data, but outputs the title card crediting "Hazuki Ren")_
### `Reorder` (WIP)

Work in progress.
### `Retime` (WIP)

Work in progress.
### `Overwrite` (WIP)

Work in progress.

### `KFX`

See the KFX page for further details.






