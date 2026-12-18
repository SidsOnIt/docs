remember to use post for incoming json, and import Json via axum

```rust
use axum::routing::get;
use std::net::{Ipv4Addr, SocketAddr};
use tokio::net::TcpListener;

#[tokio::main]
async fn main() {
    let addr = SocketAddr::from((Ipv4Addr::UNSPECIFIED, 3000));

    let listener = TcpListener::bind(addr)
        .await
        .expect("failed to bind to port 3000");

    let router = axum::Router::new()
        .route("/front", get(front_door))
        .route("/back", get(back_door));

    axum::serve(listener, router)
        .await
        .expect("failed to serve app");
}

async fn front_door() -> String {
    println!("someone entered the front door");
    "welcome to the front door, sid".to_string()
}

async fn back_door() -> String {
    println!("someone entered the back door");
    "welcome to the back door, sid".to_string()
}


```