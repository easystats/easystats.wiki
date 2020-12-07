How to debug such errors?

1. Install a [Tex-programme](https://miktex.org/)
2. Open the [windows command line](https://devblogs.microsoft.com/commandline/)
3. Add current R-file-path in the command line tool: `set PATH=C:\Program Files\R\R-4.0.3\bin\x64;%PATH%`
4. Run `R CMD Rd2pdf <filepath to effectsize folder>`, e.g. `R CMD Rd2pdf D:\mail\Documents\Coding\R\easystats\effectsize`.
5. In your user directory, you'll find a tex-file and a PDF, if successful. If not, open the `Rd2.tex` file, and compile. In case of an error, the line of the error is shown, so you can navigate there to fix the problem. In your particular case, there were two `\cr` after the itemize block, which caused following error:

```
LaTeX errors when creating PDF version.
This typically indicates Rd problems.
LaTeX errors found:
! LaTeX Error: There's no line here to end.

See the LaTeX manual or LaTeX Companion for explanation.
Type  H <return>  for immediate help.
 ...                                              
! LaTeX Error: There's no line here to end.

See the LaTeX manual or LaTeX Companion for explanation.
Type  H <return>  for immediate help.
 ...                                              
```

Here is a picture of the fixed tex-file, which compiles w/o problems. This indicated that removing the two `\cr` after `\itemize{}` can probably fix this issue.

![image](https://user-images.githubusercontent.com/26301769/101288507-56582880-37f7-11eb-8946-08c70f40113f.png)

I had this issue before, so I caught that quite quickly...

_Originally posted by @strengejacke in https://github.com/easystats/effectsize/issues/223#issuecomment-739541160_