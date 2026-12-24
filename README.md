# Go Code Metrics Analyzer

Upload a Go source file to explore its program volume and control flow. The analyzer uses Go's parser and type checker to inspect the code without running it. A Gin server returns the counts as JSON, and a browser interface displays the results.

| Report | What it shows |
| --- | --- |
| **Program volume** (Halstead) | Operator and operand frequencies, program vocabulary, length and volume |
| **Control flow** (Gilb) | Conditional complexity, relative complexity and maximum nesting depth |



https://github.com/user-attachments/assets/7a0a198c-0a9e-4243-8954-b9d4ed89a107



## Run locally

You'll need Git and Go 1.25 or later.

```sh
git clone https://github.com/Antcoray/Golang_Parser.git
cd Golang_Parser/Parser/backend
go run .
```

Start the server from `Parser/backend` so it can find the configuration and web files. Open [localhost:5005](http://localhost:5005) and choose a report. The upload controls and result labels are in Russian.

## Try the included example

Choose **Control flow metrics**, drop [ExampleCode/main.go](ExampleCode/main.go) onto the page and click **Загрузить файл на сервер** (Upload file).

Look for the `if 8 == 8` inside two nested `for` loops. The condition is always true, but it still counts as a conditional in the source. With the outermost level counted as zero, the expected maximum nesting depth is **2**.

Then open **Program volume metrics** and upload the same file. The frequency table shows which operators and operands occur most often. The browser calculates Halstead volume as `length × log₂(vocabulary)`, where length counts all occurrences and vocabulary counts distinct operators and operands.

## Use the API

Both endpoints accept a multipart POST with a single field named `file`. From `Parser/backend`, run either command in a second terminal.

```sh
curl -F "file=@../../ExampleCode/main.go" http://localhost:5005/uploadvol
curl -F "file=@../../ExampleCode/main.go" http://localhost:5005/uploadflow
```

## How it works

1. [Parsing and type checking](Parser/backend/routes/Utils.go) build an abstract syntax tree and resolve identifiers. This lets the analyzer distinguish a function name from a variable even when both appear as identifiers in the tree.
2. [The AST visitor](Parser/backend/routes/Visit.go) counts operators and operands and tracks nesting as it enters and leaves control structures. A separate token scan counts commas and explicit semicolons.
3. [The HTTP handlers](Parser/backend/routes/Analyzer.go) return the results to the [web interface](Parser/web).

## Scope

The analyzer checks one file at a time. Use a file that can be type-checked on its own. References to declarations in other files of the same package may prevent analysis. The counting rules are specific to this implementation, so results can differ across tools.
