```rust
use dioxus::prelude::*;
use dioxus::desktop::Config;

fn main() {
    dioxus::LaunchBuilder::new()
        .with_cfg(Config::default().with_menu(None))
        .launch(App);
}
```