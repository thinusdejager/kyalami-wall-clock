# Wall clock

Three self-contained pages for a video wall, used as web sources on a Barco
CTRL system. Each page is a single HTML file with the logo embedded, so it
needs no server of its own and nothing else to load.

| page | shows |
|---|---|
| `index.html` | logo + time + date |
| `logo.html` | logo only |
| `time.html` | time + date, no logo |

The time is South African Standard Time (UTC+2, no daylight saving) worked out
from UTC, so the player's own time-zone setting does not matter - only its
clock has to be NTP-synced.

## URL options

Add them to the address, the first with `?`, the rest with `&`.

| page | option | does |
|---|---|---|
| `index.html` | `?tz=2` | hours from UTC (default 2) |
| | `?logo=0` | hide the logo |
| | `?bg=000000` | background colour, hex without the `#` |
| `logo.html` | `?size=80` | logo width as a % of the window width, 5-100 |
| | `?bg=000000` | background colour |
| `time.html` | `?tz=2` | hours from UTC (default 2) |
| | `?date=0` | hide the date line - time only, a bit larger |
| | `?bg=000000` | background colour |

Built from the templates in the `wall-clock` toolkit; these three files are
generated output.
