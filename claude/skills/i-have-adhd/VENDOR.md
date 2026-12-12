# Vendored: i-have-adhd

`SKILL.md` in this directory is copied verbatim from the i-have-adhd project. Only the skill is
vendored; the upstream plugin's always-on SessionStart hook is deliberately not installed. See
`DESIGN.md` for that decision.

|        |                                                                    |
| ------ | ------------------------------------------------------------------ |
| Source | https://github.com/ayghri/i-have-adhd                              |
| Path   | `skills/i-have-adhd/SKILL.md`                                      |
| Commit | `658a9d0ff51e087300d864d8fa3569426337f997`                         |
| sha256 | `88955c019bbb1419ff4b49dbb1f80a867467de6233d7865af2e06a7d7b76c7d3` |

`SKILL.md` must stay byte-identical to upstream, which is why it is listed in `.prettierignore`.
Check for upstream drift with `just skill-diff ayghri/i-have-adhd i-have-adhd`; read the diff before
copying anything across, then update the commit and sha256 above.

## License

MIT License

Copyright (c) 2026 Ayoub Ghriss

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
associated documentation files (the "Software"), to deal in the Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute,
sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial
portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT
NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES
OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
