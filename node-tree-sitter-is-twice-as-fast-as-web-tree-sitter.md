You can run JavaScript through a web browser or directly on your computer through Node.js. web-tree-sitter (installed with `npm install web-tree-sitter`) can run in both the browser and natively, node-tree-sitter (installed with `npm install tree-sitter`) can only run natively but it runs faster.

Parsing Python's entire standard library (about 800,000 lines of code), we get these results on an M1 (Arm) Macbook Air with 8GB of RAM:

```
web-tree-sitter parse time: 5144ms
node-tree-sitter parse time: 2221ms
```

a 2.3x speedup.

Here's how to reproduce these results:

```sh
mkdir /tmp/tree-sitter-vs-node-tree-sitter
npm init -y
# add `"type": "module",` to package.json
npm install tree-sitter tree-sitter-cli web-tree-sitter tree-sitter-python
npx tree-sitter build-wasm node_modules/tree-sitter-python
```

Next, create a file that we will parse as a bench mark. For this test I concatenated all the files in Python's standard library into one file

```js
git clone https://github.com/python/cpython.git
git checkout f508800
find cpython/Lib/ -type f -name "*.py" -exec cat {} + > sample_python_code.py
```

Next, create the two files that will parse the code in the two possible ways:

native.js

```js
import Parser from "@curlconverter/tree-sitter";
import Python from "tree-sitter-python";
import fs from "fs";

const parser = new Parser();
parser.setLanguage(Python);

const file = fs.readFileSync("./sample_python_code.py", "utf8");

const start = process.hrtime.bigint();
parser.parse(file);
const end = process.hrtime.bigint();
console.log(`node-tree-sitter parse time: ${(end - start) / 1000000n}ms`);
```

wasm.js

```js
import Parser from "web-tree-sitter";
import fs from "fs";

await Parser.init();
const Python = await Parser.Language.load("./tree-sitter-python.wasm");
const parser = new Parser();
parser.setLanguage(Python);

const file = fs.readFileSync("./sample_python_code.py", "utf8");

const start = process.hrtime.bigint();
parser.parse(file);
const end = process.hrtime.bigint();
console.log(`web-tree-sitter parse time: ${(end - start) / 1000000n}ms`);
```

and run them:

```sh
node native.js
node wasm.js
```