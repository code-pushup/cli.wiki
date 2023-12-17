# Module architecture and responsibilities


## CLI

```mermaid
flowchart TB;

   User-- Keyboard -->Terminal;
   Terminal-- Prompt -->User;
   Terminal-- execute CLI with args -->CLI-Argument-Parsing;
   CLI-Argument-Parsing-- args with defaults -->Rc-Middleware;
   Rc-Middleware-- rc overwritten by args -->Command-Argument-Parsing;
   Command-Argument-Parsing-- command transforms -->Command-Execution;
   Command-Execution-- validate options -->Core-Logic;
   Core-Logic-- options with defaults -->Logic-Execution;


   click CLI-Argument-Parsing "./" "view source"

```
_[docs for the diagram](http://mermaid.js.org/syntax/flowchart.html)_

