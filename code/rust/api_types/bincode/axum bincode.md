```rust
use axum::{http::header, response::IntoResponse, routing::get};
use serde::{Deserialize, Serialize};
use std::net::{Ipv4Addr, SocketAddr};
use tokio::net::TcpListener;

#[tokio::main]
async fn main() {
    let addr = SocketAddr::from((Ipv4Addr::UNSPECIFIED, 3000));

    let listener = TcpListener::bind(addr)
        .await
        .expect("failed to bind to port 3000");

    let router = axum::Router::new().route("/bin", get(get_bincode_user));

    axum::serve(listener, router)
        .await
        .expect("failed to serve app");
}

#[derive(Serialize, Deserialize, Clone)]
struct User {
    name: String,
    age: u8,
}

async fn get_bincode_user() -> impl IntoResponse {

    let me = User {
        name: "sid".to_string(),
        age: 32,
    };

    let bytes = bincode::serialize(&me).expect("Serialization failed");

    ([(header::CONTENT_TYPE, "application/octet-stream")], bytes)
}

```