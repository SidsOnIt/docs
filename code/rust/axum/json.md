needs serde --features derive

```rust
use axum::{Json};

#[derive(Serialize, Deserialize)]
struct User {
    name: String,
    age: u8,
}

async fn get_struct() -> Json<User> {
    let me = User {
        name: "sid".to_string(),
        age: 32,
    };
    Json(me)
}
```