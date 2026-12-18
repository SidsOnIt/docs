### main.css
```css
body, #main {
    margin: 0;
    width: 100vw;
    height: 100vh;
    overflow: hidden;
    display: flex;
}

.app-container {
    display: flex;
    justify-content: center;
    box-sizing: border-box;
    align-items: center;
    width: 100%;
    height: 100%;
    font-family: sans-serif;
}
```
### main.rs
```rust
use dioxus::desktop::Config;
use dioxus::prelude::*;

const CSS: Asset = asset!("/assets/main.css");

fn main() {
    let launcher = dioxus::LaunchBuilder::new();

    let launcher = launcher.with_cfg(
        Config::default().with_menu(None).with_window(
            dioxus::desktop::WindowBuilder::new()
                .with_always_on_top(false)
                .with_title("MyApp"),
        ),
    );
    launcher.launch(app);
}

#[component]
fn app() -> Element {
    rsx! {
        document::Link { rel: "stylesheet", href: CSS}
        div {
            class: "app-container",
            background_color: "black",
            padding: "5px",

            div {
                width: "100%", height: "100%",
                border_radius: "5px",
                background_color: "orangered",
                
                //START HERE
            }
        }
    }
}

```