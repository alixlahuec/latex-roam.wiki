## Block/Page Embeds

```latex
% Both {{embed: ... }} and {{[[embed]]: ...}} are recognized.
% Note: embed contents are currently parsed as a single block of content.
% - structure of child blocks will not be represented
% - be careful about nested embeds, behavior is not well-tested

% Block embeds
Lorem ipsum {{embed: ((uid))}}
% LaTeX
Lorem ipsum <block contents>

% Page embeds
Lorem ipsum {{embed: [[page]]}}
% LaTeX
Lorem ipsum <page contents>

```

## Footnotes

### Using the astrolabe `(( ... ))`

```latex
% Roam
Lorem ipsum ((some footnote content))

% LaTeX
Lorem ipsum \footnote{some footnote content}

```

### Using a popover `{{=: ... }}`

```latex
% Roam
Lorem ipsum sed {{=: elit | dolor amet}}

% LaTeX
Lorem ipsum sed elit \footnote{dolor amet}

```

## Interactive Elements

All interactive markup (`{{iframe}}, {{POMO}}, {{word-count}} ...`) will be removed from the document.
Embeds and popovers will be parsed ; any custom content in double braces `{{ }}` will be left as is.

## Tables

```latex
% Blocks matching the following Roam syntax will be parsed as table blocks
% Note: both {{table}} and {{[[table]]}} are recognized
{{table}} <optional:label> <optional:caption>

% If the table is labelled, e.g by `myTable`, the table can be referenced in-text
% with {{table:myTable}}. The parser will replace with \ref{table:myTable}

| Col1  | Col2  | Col3  |
| ----- | ----- | ----- |
| Cell1 | Cell2 | Cell3 |

%% Basic markup
{{table}}
%% LaTeX
\begin{table}[h!]
\centering
\begin{tabular}{l l l} % Column alignments are determined by the text alignment of the header cells (default: l)
   \hline
   Col1 & Col2 & Col3 \\
   Cell1 & Cell2 & Cell3 \\
   \hline
\end{tabular}
\end{table}

%% With label
{{table}} `myTable`
%% LaTeX
\begin{table}
...
\label{table:myTable}
\end{table}

%% With caption
{{table}} Some caption text
%% LaTeX
\begin{table}
...
\caption{Some caption text}
\end{table}

```