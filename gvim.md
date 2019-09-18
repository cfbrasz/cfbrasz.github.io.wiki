Useful vim commands:

`:%s/old/new/gc` - find each occurrence globally in file, prompt whether to substitute

Example: in converting from the fluid lab wiki to this one, I used
```
:%s/<\/nowiki>/\r\`\`\`/gc
```
to convert `</nowiki>` to ``` (adding a line break beforehand with `\r`). Note how special characters like ` and / need to be escaped with \\.

Other iterations:

`:s/old/new` - replace 'old' with 'new' (first instance)

`:s/old/new/g` - globally in line (all instances)

`:%s/old/new/g` - globally in file

`:#,#s/old/new/g` - range of line numbers for substitution


## grep commands (put in own page)

`grep -r -n "singular matrix" *`

Recursive search of all files for singular matrix.
(-n gives line numbers, -r recursive)

```
grep -n Delta `find . -name '*.h'`
```
Recursive of all .h files for Delta
(`-r` wouldn't work with `*.h`)
```
grep -Fn "slip_surfel_dynamics" *.h *.cc | grep -v "noslip_surfel"
```
`-v` negates the `grep` -- print all lines that don't have word in them