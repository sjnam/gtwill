# GTWILL — mini-indexes for literate Go

[![License: Unlicense](https://img.shields.io/badge/license-Unlicense-blue.svg)](LICENSE)

**GTWILL** is the [GWEB](https://github.com/sjnam/gweb) counterpart of Donald
Knuth's **CTWILL**. It weaves a `.gw` file as `gweave` does, but sets the pages in
facing pairs, with a **mini-index** at the foot of every right-hand page: the
identifiers that the two pages use but do not define, each with its meaning and
the section that defines it.

```text
appendChar: func( ), §53.          mem: [ ]memoryWord, §132.          printCurrentString: func( ), §85.
curLength: func( ) int32, §52.     memEnd: pointer, §134.             printLn: func( ), §69.
flushChar: func( ), §53.           memMin = 0, §13.                   printStr: func( ), §72.
hh: twoHalves, §129.               memoryWord = struct, §129.         showBox: func( ), §218.
```

## Install

```sh
make            # build bin/gtwill, bin/gtwill-refsort, bin/gtwill-twinx
make install    # the commands into GOBIN, the TeX macros into TEXMFHOME
```

Building needs only Go. Typesetting needs GWEB's `gwebmac.tex` and `luatex` or
`pdftex`.

## Usage

```sh
gtwill foo.gw [foo.ch]                  # -> foo.tex, foo.aux
luatex foo                              # first pass: -> foo.pdf, foo.mref
gtwill-refsort < foo.mref > foo.smref   # sort the mini-index entries
luatex foo                              # second pass: final pages
```

Delete `foo.smref` and start over whenever the web changes.

To merge the indexes of several programs into one:

```sh
gtwill-twinx foo.tex bar.tex ... > index.tex
luatex index
```

Where `gtwill` gets a meaning wrong, correct it with hints in a change file:

| code                  | effect                                                  |
|-----------------------|---------------------------------------------------------|
| `@$id {PROG}12 tex@>` | `id` means `tex`, defined in section 12 of program PROG |
| `@$id "pkg" tex@>`    | `id` means `tex`, defined in package `pkg`              |
| `@%`                  | make the `@$`s that follow in this section temporary    |
| `@-id@>`              | no entry for `id` in this section                       |
| `@r`                  | don't split the next section; start a right-hand page   |

## Documentation

The manual covers the rest: hints, tuning the pages, and the differences from
CTWILL. Build it with `make manual`, or `make manual-ko` for Korean.

GTWILL is itself a literate program: [`gtwill.ch`](gtwill.ch) is a change file for
GWEB's `gweave.gw`. Read its listing with `make doc`.

## License

Public domain, under [the Unlicense](LICENSE).
