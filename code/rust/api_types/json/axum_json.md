```rust
use axum::{Json, routing::get};
use serde::{Deserialize, Serialize};
use std::net::{Ipv4Addr, SocketAddr};
use tokio::net::TcpListener;

#[tokio::main]
async fn main() {
    let addr = SocketAddr::from((Ipv4Addr::UNSPECIFIED, 3000));

    let listener = TcpListener::bind(addr)
        .await
        .expect("failed to bind to port 3000");

    let router = axum::Router::new().route("/get_struct", get(get_struct));

    axum::serve(listener, router)
        .await
        .expect("failed to serve app");
}

#[derive(Serialize, Deserialize, Clone)]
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