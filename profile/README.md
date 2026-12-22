<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="wordmark-dark.png">
    <img src="wordmark-light.png" alt="NullScript" width="300" height="64">
  </picture>
</h1>

**JavaScript's closest cousin.**<br>
A parody language you can already read, with a fast, real compiler written in Rust.

[Documentation](https://nullscript.js.org) · [Playground](https://nullscript.js.org/playground) · [npm](https://www.npmjs.com/package/nullscript) · [VS Code extension](https://marketplace.visualstudio.com/items?itemName=nullscript-lang.nullscript-intelligence)

</div>

```js
asyncly func loadUser(id) {
  trythis {
    constant response = awaiting fetch(`/api/users/${id}`);
    return awaiting response.json();
  } catchit (error) {
    terminal.error(error.message);
  }
}
```

If you can read JavaScript, you can read this. The compiler turns it into plain JavaScript that runs in Node.js or a browser, and every npm package works.

## Projects

| Project | What it is |
| --- | --- |
| [nullscript](https://github.com/nullscript-lang/nullscript) | The language: a compiler and command line tool written in Rust |
| [nullscript-intelligence](https://github.com/nullscript-lang/nullscript-intelligence) | The VS Code extension |
| [docs](https://github.com/nullscript-lang/docs) | The website, with guides, a keyword reference, and the playground |

## Take part

Everything here is open source under the MIT license, and contributions of any size are welcome.

- **Found a bug or have an idea?** [Open an issue](https://github.com/nullscript-lang/nullscript/issues)
- **Want to write code?** Start with the [contributing guide](https://github.com/nullscript-lang/nullscript/blob/main/CONTRIBUTING.md)
- **Better with words?** The [docs](https://github.com/nullscript-lang/docs) are plain Markdown files
