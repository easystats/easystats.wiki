How to debug such errors?

1. Install a [Tex-programme](https://miktex.org/)
2. Open the [windows command line](https://devblogs.microsoft.com/commandline/)
3. Add current R-file-path in the command line tool: `set PATH=C:\Program Files\R\R-4.0.3\bin\x64;%PATH%`
4. Run `R CMD Rd2pdf <filepath to effectsize folder>`, e.g. `R CMD Rd2pdf D:\mail\Documents\Coding\R\easystats\effectsize`.
5. In your user directory, you'll find a tex-file and a PDF, if successful. If not, open the `Rd2.tex` file, and compile. In your case, there were two `\cr` after the itemize block:

![image](https://user-images.githubusercontent.com/26301769/101288507-56582880-37f7-11eb-8946-08c70f40113f.png)

I had this issue before, so I caught that quite quickly...

_Originally posted by @strengejacke in https://github.com/easystats/effectsize/issues/223#issuecomment-739541160_