```rust
use axum::{http::StatusCode, response::Html, routing::get, Router};
use std::net::SocketAddr;
use tokio::fs;

async fn index() -> Result<Html<String>, StatusCode> {
    let html = fs::read_to_string("src/page.html").await
        .map_err(|_| StatusCode::NOT_FOUND)?;
    Ok(Html(html))
}

#[tokio::main]
async fn main() {
    let app = Router::new().route("/", get(index));
    let addr: SocketAddr = "0.0.0.0:3003".parse().unwrap();
    println!("listening on http://{addr}");
    axum::serve(tokio::net::TcpListener::bind(addr).await.unwrap(), app)
        .await
        .unwrap();
}
```