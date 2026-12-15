Thank you for wanting to help! The full guide is [CONTRIBUTING.md](https://github.com/Rover1218/PixelPerch/blob/main/CONTRIBUTING.md). In short:

1. **Small fix?** Send a pull request. **Something bigger?** Open an issue or discussion first, so nobody works for nothing.
2. **Pick an [open issue](https://github.com/Rover1218/PixelPerch/issues)** and name it in your pull request (`Fixes #123`).
3. **One fix or one feature per pull request**, started from the newest `main`. Not 10 or 15 issues together: small ones are checked and merged much sooner.
4. **Fill in the template**, and run `cargo test` before you send it.
5. **New text needs a line in every language** in `src/i18n/lang`.
6. **Don't name AI tools as co-authors** in commits. A check on GitHub looks for this.

Every change is run and tried on a real PC before it is merged. Open issues and pull requests are looked at every 7 days.

## Build it yourself

You need [Rust](https://rustup.rs) with the Visual Studio C++ build tools.

```powershell
git clone https://github.com/Rover1218/PixelPerch
cd PixelPerch
cargo test
cargo build --release
```

`target\release\pixelperch.exe` is the app. Renamed to `PixelPerch-Setup.exe`
it is the setup. How the code is put together and how releases are made is in
[CLAUDE.md](https://github.com/Rover1218/PixelPerch/blob/main/CLAUDE.md), for people as well as for coding agents.
