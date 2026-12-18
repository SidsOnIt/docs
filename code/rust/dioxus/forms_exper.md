```rust
use dioxus::prelude::*;


fn main() {
    dioxus::launch(App);
}

#[component]
fn App() -> Element {
    rsx! {
        ContactForm {}

    }
}

#[derive(Default, Clone, PartialEq)]
struct ContactData {
    first_name: String,
    last_name: String,
}

#[component]
fn ContactForm() -> Element {
    let mut form = use_signal(ContactData::default);

    rsx! {
        my_input {
            title: "first name".to_string(),
            // Capture the string as 'val' (the forwarded parameter)
            on_input: move |val| form.write().first_name = val,
        }
        my_input {
            title: "last name".to_string(),
            on_input: move |val| form.write().last_name = val,
        }
        button{
            style: "width:50px; height:50px; background-color: red;",
            onclick: move |_| {
                println!("{} {}", form().first_name, form().last_name)
            }


    }
}}


#[component]
fn my_input(title: String, on_input: EventHandler<String>) -> Element {
    rsx!{
        div { style:"display:flex; flex-direction:row;height:30px; align-items:center;",
            p{"{title}"}
            input {
                    oninput: move |evt| on_input.call(evt.value())
                } }
    }
}
```