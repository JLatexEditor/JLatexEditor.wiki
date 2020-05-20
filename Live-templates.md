## Live Templates

Live templates are abbreviation for recurring (and probably annoying) LaTeX code.  They can be expanded by typing the template name and pressing `tab`.

JLE provides a set of predefined life templates for several use cases (see list below).  Additional live templates can be defined through the user via _Settings -> Template Editor_.

List of predefined life templates:

<table class="wiki">
<tr><td><b>Template</b></td><td><b>Expansion</b></td></tr>

<tr><td>item</td><td><pre class="wiki">\begin{itemize}
  \item |
\end{itemize}</pre></td></tr>
<tr><td>enum</td><td><pre class="wiki">\begin{enumerate}
  \item |
\end{enumerate}</pre></td></tr>
<tr><td>i</td><td><pre class="wiki">\item </pre></td></tr>
<tr><td>tikz</td><td><pre class="wiki">\begin{tikzpicture}
  |
\end{tikzpicture}</pre></td></tr>
<tr><td>fig</td><td><pre class="wiki">\begin{figure}
  |
  \caption{<i>caption</i>}
  \label{fig:<i>label</i>}
\end{figure}</pre></td></tr>
<tr><td>center</td><td><pre class="wiki">\begin{center}
  |
\end{center}</pre></td></tr>
<tr><td>align</td><td><pre class="wiki">\begin{align<i>*</i>}
  |
\end{align<i>*</i>}</pre></td></tr>
<tr><td>eq</td><td><pre class="wiki">\begin{equation<i>*</i>}
  |
\end{equation<i>*</i>}</pre></td></tr>
<tr><td>eqn</td><td><pre class="wiki">\begin{eqnarray<i>*</i>}
  |
\end{eqnarray<i>*</i>}</pre></td></tr>
<tr><td>verb</td><td><pre class="wiki">\begin{verbatim}
  |
\end{verbatim}</pre></td></tr>
<tr><td>sec</td><td><pre class="wiki">\section{<i>name</i>}\label{sec:<i>label</i>}
|</pre></td></tr>
<tr><td>ssec</td><td><pre class="wiki">\subsection{<i>name</i>}\label{sec:<i>label</i>}
|</pre></td></tr>
<tr><td>sssec</td><td><pre class="wiki">\subsubsection{<i>name</i>}\label{sec:<i>label</i>}
|</pre></td></tr>
<tr><td>frame</td><td><pre class="wiki">\begin{frame}
  \frametitle{<i>title</i>}
  |
\end{frame}</pre></td></tr>
<tr><td>it</td><td><pre class="wiki">\textit{<i>text</i>}|</pre></td></tr>
<tr><td>bf</td><td><pre class="wiki">\textbf{<i>text</i>}|</pre></td></tr>
<tr><td>tt</td><td><pre class="wiki">\texttt{<i>text</i>}|</pre></td></tr>
<tr><td>emph</td><td><pre class="wiki">\emph{<i>text</i>}|</pre></td></tr>
<tr><td>tab</td><td><pre class="wiki">\begin{tabular}{|<i>c</i>|}
  |
\end{tabular}</pre></td></tr>
<tr><td>env</td><td><pre class="wiki">\begin{<i>env</i>}<i>opt</i>
  |
\end{<i>env</i>}</pre></td></tr>

</table>