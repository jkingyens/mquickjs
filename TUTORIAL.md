# mquickjs Tutorial

## Introduction

`mquickjs` is a small, embeddable Javascript engine. It is based on QuickJS, but with a focus on simplicity and a smaller footprint.

This tutorial will guide you through the process of building and using `mquickjs`.

## Building

To build `mquickjs`, you need a C compiler (like `gcc`) and `make`. Run the following command in the root of the project:

```bash
make
```

This will create two executables: `mqjs` (the javascript interpreter) and `example` (a C example of how to use the `mquickjs` library).

## Running JavaScript files

You can run a JavaScript file by passing it as an argument to the `mqjs` executable. For example, to run the `test_closure.js` example:

```bash
./mqjs tests/test_closure.js
```

## Interactive Mode (REPL)

If you run `mqjs` without any arguments, it will start an interactive shell (REPL - Read-Eval-Print Loop). You can type any JavaScript code and it will be executed.

```bash
./mqjs
mquickjs v0.1.0
> let a = 1;
undefined
> a + 2
3
> console.log("Hello from the REPL!");
Hello from the REPL!
undefined
>
```
To exit the REPL, press `Ctrl-C`.

## "Hello, World!" Example

Here's a simple "Hello, World!" example in `mquickjs`. Create a file named `hello.js`:

```javascript
// hello.js
function greet(name) {
  return "Hello, " + name + "!";
}

console.log(greet("World"));
```

Now, run it with `mqjs`:

```bash
./mqjs hello.js
```

You should see the output:

```
Hello, World!
```

## Running Tests

The project comes with a set of tests. To run them, use the following command:

```bash
make test
```
