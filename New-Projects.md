# New projects

`toolgun project new` makes a project from the install's templates, the same
way the launcher's project creator and `sbox-cli --new` make one:

```console
$ toolgun project new "My Cool Game" --template game.playercontroller --folder ~/Games
/home/me/Games/my_cool_game/my_cool_game.sbproj
toolgun: created My Cool Game from the game.playercontroller template
```

The new `.sbproj` goes to standard output and the note to standard error, so a
script can take the path alone.

| Option | Default | What it does |
|---|---|---|
| `TITLE` | (required) | The project's title; its ident is made from it |
| `--template NAME` | The first template | The template folder's name, matched without regard to case |
| `--folder DIR` | The working directory | Where the project's folder is made |
| `--engine DIR` | Found as in [Engine](Engine) | The install whose templates to use |

## Templates

```console
$ toolgun project templates
game.minimal           game   Game - Empty              The bare minimum required to create a game in s&box
game.playercontroller  game   Game - Player Controller  Contains a First Person, Third Person, and Top-Down Example
addon.minimal          addon  Addon                     Create a custom addon for any game you wish to target
sandbox.map            addon  Map                       Create a map that works for most games
sandbox.addon          addon  Sandbox Game Addon        Create a custom entity for Sandbox Game
```

A template is a folder in the install's `templates/` whose `$ident.sbproj` has
`Metadata.ProjectTemplate`. They are listed in that block's `Order`, as the
launcher shows them; a template whose file cannot be read is left out.

## What is made

1. The ident: the title in lower case, each character other than a letter,
   digit or underscore made an underscore, underscores trimmed from the ends,
   at most 32 characters. `My Cool Game!` is `my_cool_game`. A title with no
   letters or digits is refused.
2. The folder `<folder>/<ident>`. An existing one is refused.
3. The template's files. `$ident` in a name becomes the ident; `$ident` and
   `$title` inside `.cs` and `.json` files become the ident and the title.
   Hidden folders and the template's own `$ident.sbproj` are not copied.
4. `<ident>.sbproj`: the template's settings in their order, with the new
   `Ident` and `Title`, `Org` set to `local`, `Type` set to `game` when the
   template has none, and no `Metadata.ProjectTemplate`.
5. `.gitignore` from the install's `templates/template.gitignore`.

The new project passes `toolgun project check`.

## Next

[Troubleshooting](Troubleshooting) covers what can go wrong.
