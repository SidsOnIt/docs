```rust
use dioxus::{prelude::*};

//needs to be nested in div with set thickness and display: inline-block;
  

#[derive(PartialEq, Clone, Debug)]
pub struct RibbonData {
    pub value: f32,
    pub color: String
}


#[component]
pub fn RibbonBar(is_vertical: bool, length: i32, data: Vec<RibbonData>) -> Element {
    rsx! {
            div {
                style: if is_vertical {"overflow: hidden;display: flex; flex-direction: column-reverse; width: 100%; height:{length}px;"}
                else {"overflow: hidden;display: flex; flex-direction: row; width:{length}px; height: 100% ;"},
            for item in data {
                div {
                    style: if is_vertical {"width: 100%; height: {item.value}%; background-color: {item.color};"}
                    else {"width: {item.value}%; height: 100%; background-color: {item.color};"}
                }
            }
        }
    }
}
```