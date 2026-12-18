```rust
use dioxus::prelude::*;
use dioxus_desktop::{Config, WindowBuilder};

fn main() {
    dioxus::LaunchBuilder::new()
        .with_cfg(
            Config::default()
                .with_menu(None)
                .with_window(
                    WindowBuilder::new()
                        .with_decorations(false)  // removes top title bar
                        .with_transparent(false)
                )
        )
        .launch(App);
}
```