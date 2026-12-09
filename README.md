# Holiday Theme for Orca

![Holiday Eve (dark) and Holiday Morning (light)](assets/cover.png)

Cozy holiday-season colors for [Orca](https://github.com/stablyai/orca): pine greens, cranberry reds,
warm gold and snow white. Comes in a dark and a light variant, each with a matching terminal palette.

| Theme                     | Mode  | Feel                                                    |
| ------------------------- | ----- | ------------------------------------------------------- |
| **Holiday Eve (Dark)**    | dark  | Pine forest at night, cranberry accents, gold firelight |
| **Holiday Morning (Light)** | light | Fresh snow, evergreen, ribbon red and gilded gold       |

## What's included

- **App themes** (`themes/`): the full Orca UI (sidebars, tabs, chat, diffs, git decorations) and
  editor syntax colors.
- **Terminal themes** (`terminal/`): 16-color ANSI palettes, cursor and selection to match.

### Syntax palette

| Role                | Holiday Eve | Holiday Morning |
| ------------------- | ----------- | --------------- |
| Keywords, tags      | `#ff6b74` holly berry | `#b3202c` cranberry |
| Strings             | `#9fe0b5` mint pine   | `#1f7a4d` evergreen |
| Functions           | `#f5c86a` gold        | `#9a6400` gilded gold |
| Types, classes      | `#8fd3f0` ice         | `#1f6a94` winter sky |
| Numbers, constants  | `#c79bf2` sugarplum   | `#7a3fa6` plum |
| Parameters          | `#ffb38a` gingerbread | `#b2531e` gingerbread |
| Comments            | `#7f9688` frosted sage | `#7c8a80` sage |

## Install

```sh
orca plugin install petercr/orca-holiday-theme
```

Then choose the themes in Orca's **Settings → Appearance**: pick **Holiday Eve (Dark)** or
**Holiday Morning (Light)** as the app theme and the matching terminal theme. It's content only
(colors), so Orca installs it without asking for any permissions.

## Develop

```sh
orca plugin validate .
orca plugin dev watch .    # loads this folder into Orca and reloads on save; Ctrl-C unloads it
```

Each theme file must stay under 16 KiB. App theme tokens that are left out are derived from
`--background` and `--foreground`. See the
[Orca plugin authoring docs](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-authoring.md).

## License

MIT
