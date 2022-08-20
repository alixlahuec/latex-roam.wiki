## Code

## Inline

```latex
%% Roam
Some `inline code`
%% LaTeX
Some \verb|inline code|
```

### Code Blocks

````latex
%% Roam
```javascript
function myFunc(){
}
```

%% LaTeX
\begin{verbatim}
function myFunc(){
}
\end{verbatim}
````

## Citekeys

```latex

% Single citekey

%% Inline
%%% Roam
Lorem ipsum sed [[@citekey]]
%%% LaTeX
Lorem ipsum sed \textcite{citekey}

%% In parentheses
%%% Roam
Lorem ipsum ([[@citekey]])
%%% LaTeX
Lorem ipsum (\cite{citekey})

%% In parentheses, with surrounding text
%%% Roam
Lorem ipsum (see [[@citekey]], which details this)
%%% LaTeX
Lorem ipsum (see \cite{citekey}, which details this)

% Multiple citekeys
% Note: spacing before/after separators does not need to be consistent

%% Comma-separated
%%% Roam
Lorem ipsum ([[@citekey]], [[@anotherCitekey]], [[@someOtherCitekey]])
%%% LaTeX
Lorem ipsum (\cite{citekey, anotherCitekey, someOtherCitekey})

%% Semicolon-separated
%%% Roam
Lorem ipsum ([[@citekey]]; [[@anotherCitekey]]; [[@someOtherCitekey]])
%%% LaTeX
Lorem ipsum (\cite{citekey, anotherCitekey, someOtherCitekey})

%% With surrounding text
%%% Roam
Lorem ipsum (see works such as [[@citekey]], [[@anotherCitekey]] ; and others)
%%% LaTeX
Lorem ipsum (see works such as \cite{citekey, anotherCitekey} ; and others)
```

## Formatting

### Simple markup

```latex
% Bold
%% Roam
**bold text**
%% LaTeX
\textbf{bold text}

% Italics
%% Roam
__italicized text__
%% LaTeX
\textit{italicized text}

% Highlights
%% Roam
^^highlighted text^^
%% LaTeX
\hl{highlighted text}
```

### Combinations

```latex
% Double markup

%% Roam
**__bolded italics__**
%% LaTeX
\textbf{\textit{bolded italics}}

% Triple markup

%% Roam
^^**__highlighted bolded italics__**^^
%% LaTeX
\hl{\textbf{\textit{highlighted bolded italics}}}
```

## Images

```latex
% Figures are named with a standard pattern: figure-{index}.{filetype},
% where {index} is the order in which the figure was processed by the parser.
%
% If the image is labelled, e.g by `myFigure`, the figure can be referenced in-text
% with {{fig:myFigure}}. The parser will replace with \ref{fig:myFigure}
%
% Note: Images need to be publicly available in order to be exported

% Basic example
%% Roam
![A caption](http://example.com/myfigure.png)
%% LaTeX
\begin{figure}[p]
\includegraphics[width=\textwidth]{figure-1.png}
\caption{A caption}
\end{figure}

% With label
%% Roam
![A caption](http://example.com/myfigure.png) `myFigure`
%% LaTeX
\begin{figure}[p]
\includegraphics[width=\textwidth]{figure-1.png}
\caption{A caption}
\label{fig:myFigure}
\end{figure}

% With label + description
%% Roam
![A caption](http://example.com/myfigure.png) `myFigure` Additional description
%% LaTeX
\begin{figure}[p]
\includegraphics[width=\textwidth]{figure-1.png}
\caption{A caption}
\label{fig:myFigure}
\medskip
Additional description
\end{figure}

```

## Links

```latex
% Outbound links

%% Roam
[outbound link](http://example.com)
%% LaTeX
\href{http://example.com}{outbound link}

% Internal links

%% Roam
referencing a [concept]([[another page]])
%% LaTeX
referencing a concept
```

## Math

```latex

% Inline math

%% Roam
Lorem ipsum sed $$LaTeX$$
%% LaTeX
Lorem ipsum sed $LaTeX$


% Math block
% If the equation is labelled, e.g by `myEquation`, the equation can be referenced in-text
% with {{eq:myEquation}}. The parser will replace with \ref{eq:myEquation}

%% Roam
$$LaTeX math$$
%% LaTeX
\begin{equation}
LaTeX math
\end{equation}

% With label

%% Roam
$$LaTeX math$$ `myEquation`
%% LaTeX
\begin{equation}\label{eq:myEquation}
LaTeX math
\end{equation}

```