# egui Modules & Project Structure — Contact Book

**Learn egui in Neovim — Episode 24**

Build a Contact Book organized with Rust file-based modules: `src/models/` for data types and `src/ui/` for reusable UI functions.

## Project Structure
```
src/
  main.rs          — mod declarations & entry point
  app.rs           — MyApp struct & eframe::App impl
  models/
    mod.rs          — pub use re-exports
    contact.rs      — Contact struct
  ui/
    mod.rs          — pub use re-exports
    contact_list.rs — selectable contact list
    contact_form.rs — add contact form
```

## Prerequisites
- Rust installed ([rustup.rs](https://rustup.rs))

## Run
```bash
cargo run
```

## Key Concepts
- `mod` declarations for file-based modules
- `pub` and `pub use` for visibility and re-exports
- `crate::` paths for cross-module imports
- Separating models from UI logic
- Directory-based module organization (`models/mod.rs`)

## Series
Part of the [Learn egui in Neovim](https://www.youtube.com/@GoCelesteAI) series.
