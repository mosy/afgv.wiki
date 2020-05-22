# Konvertering av oppgavefilene i0XXXX.tex, fra TEX til LATEX. 

For å konvertere alle oppgavene i src mappen til å virke med latex er det behov til å bytte ut mye av syntaksen i filene. Til dette kan en bruke vim substitute. Denne siden skal være en dokumentasjon av søkestrenger som er brukt. 

For å erstatte brukes tip 97 i practial vim

1. Søk  /søkestreng
2. :vimgrep // **/*.tex for å finne alle tex filer og forandre alle. 
3. :set hidden # for å kunne navigere vek fra en fil uten å lagre
4. :cfdo %s//erstatningsstreng. 
5. :cfdo update skriver alle filer. 

## bytte av epsfbox med includegraphics[width=15.5cm]

/epsfbox
:vimgrep // **/*.tex
:set hidden 
:cfdo %s//includegraphics[width=15.5cm]/gc
:cfdo update

\medskip
\item
til
\begin{itemize}
\item

/^\\medskip\n^\\item
:vimgrep // **/*.tex
:set hidden
:cfdo %s//\\begin{itemize}\r\\item/g
:cfdo update


:%s/^\\medskip\n^\\item/\\begin{itemize}\r\\item/g


for siste del av \item
legger først til \end{itemize}

:%s/^\\item.*\n\_^\\medskip/&\\end{itemize}/g

For deretter å erstatte med bare end{itemize}

:%s/medskip\\end/end/g/:

