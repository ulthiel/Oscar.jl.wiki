These are some personal notes on working with [OSCAR](https://www.oscar-system.org/).

## Development

### Building documentation

Build the OSCAR documentation with
```julia
julia> build_doc(;open_browser=false)
```

If you added references to docs/oscar_references.bib then run
```
$ bibtool docs/oscar_references.bib -o docs/oscar_references.bib
```

from the OSCAR root directory.

Sync a local copy of the documentation via
```bash
$ rsync -a SERVER:/home/thiel/Oscar.jl/docs/build/ /Users/thiel/Tmp/Oscar-Doc
```

## Misc

### Shell alias for OSCAR

You can define a shell alias for OSCAR (to put in your BASH profile for example) as follows: 

```
alias oscar="julia -e 'using Oscar;' -i"
```