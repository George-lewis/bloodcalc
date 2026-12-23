# bloodcalc

> **Unmaintained.** bloodcalc is an AI-written rewrite of
> [rustcalc3](https://github.com/George-lewis/rustcalc3), made quickly to try out the Blood
> language. It has not been reviewed, it is not maintained, and bugs in it will not be fixed.
> Use rustcalc3 instead.

An exact calculator for the terminal, written in [Blood](https://github.com/anomalyco/blood).
It is a port of rustcalc3 and follows the same specification (in `spec/`).

```
$ bloodcalc 'sqrt(8) * sqrt(2)'
4
$ bloodcalc '5 km / 2 h to m/s'
0.6944444444 m/s
```

## Build and test

```sh
blood build --release -o bloodcalc
blood test
```

`blood test` runs the unit tests and every transcript in `spec/`.

## Use

- `bloodcalc EXPRESSION...` evaluates one statement.
- `bloodcalc -f FILE` runs a script. If stdin is not a terminal, it is read as a script.
- `bloodcalc` with no arguments starts the interactive mode, which has a line editor,
  coloured input, history and configurable prompts.
- `bloodcalc --help` lists the options.

The files are kept here:

| File | Path |
| --- | --- |
| RC file (statements run at start) | `~/.config/bloodcalc/rc` |
| Config file (theme, prompts) | `~/.config/bloodcalc/config.toml` |
| Your own themes | `~/.config/bloodcalc/themes/NAME.toml` |
| History | `~/.local/state/bloodcalc/history` |

`XDG_CONFIG_HOME` and `XDG_STATE_HOME` change these folders. `bloodcalc --init` writes
the RC file and the config file from their templates. `bloodcalc --dump-theme` prints a
built-in theme, which you can use to start your own.

## Differences from rustcalc3

- Ctrl-C while a statement runs stops the program, not just the statement.
- Errors in a TOML file have different wording, because the TOML parser is different.
- The prompt's `{time}` and `{date}` accept these strftime directives: `%Y %y %m %d %e
  %H %M %S %N %a %A %b %B %F %T %I %p %P %k %l %D %R %z %Z %n %t %%`.

## Layout

- `src/`: the calculator. The number engine is in `bignum`, `real`, `number`, `ops`,
  `decide` and `format`. Units are in `quantity`. The language is in `lexer`, `parser`,
  `eval` and `session`. The program is in `main`, `cli`, `runner`, `repl` and `editor`.
- `themes/`: the built-in themes. `tools/gen_themes.py` makes `src/themes_builtin.blood`
  from them.
- `spec/`: the specification and its transcripts.
