```rust
use dioxus::{prelude::*};

  

#[component]
pub fn Chart() -> Element {
    let view_height = 100;
    let data = vec![10,8,12,11,55,45,66,71,69,44,77,98];
    let total_width = 150.0;

    let points = data.iter().enumerate().map(|(i, &val)| {
    // 1. Convert everything to f32 for precision
    let step = total_width / (data.len() - 1) as f32;
    let x = i as f32 * step;
    let y = (view_height as f32) - (val as f32);
    format!("{x:.2},{y:.2}") // .2 keeps the string reasonably short
}).collect::<Vec<_>>().join(" ");

    rsx! {
            div{
                style:"align-content: center;margin: 0px;width:{total_width}px;height:{view_height}px;background-color: red;",
            svg {
                polyline {
                    fill: "none",
                    stroke: "white",
                    stroke_width: "2",
                    points: "{points}"
                }
            }
        }
    }
}
```