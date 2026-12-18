add keys in project

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout key.pem -out cert.pem -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost"
```

cargo.toml

```toml
...etc
[dependencies]
axum = "0.7"
axum-server = { version = "0.7", features = ["tls-rustls-no-provider"] }
rustls = { version = "0.23", features = ["ring"] }
tokio = { version = "1", features = ["full"] }

```

use.example

```rust

use axum::{http::StatusCode, response::Html, routing::get, Router};
use axum_server::tls_rustls::RustlsConfig;
use rustls::crypto::ring::default_provider;
use std::net::SocketAddr;
use std::path::PathBuf;
use tokio::fs;

async fn index() -> Result<Html<String>, StatusCode> {
    let html = fs::read_to_string("src/page.html")
        .await
        .map_err(|_| StatusCode::NOT_FOUND)?;
    Ok(Html(html))
}

#[tokio::main]
async fn main() {
    default_provider()
        .install_default()
        .expect("Failed to install rustls crypto provider");

    let config = RustlsConfig::from_pem_file(
        PathBuf::from("cert.pem"),
        PathBuf::from("key.pem"),
    )
    .await
    .expect("Failed to load TLS cert/key");

    let app = Router::new().route("/", get(index));
    let addr: SocketAddr = "0.0.0.0:3003".parse().unwrap();

    println!("listening on https://{addr}");
    axum_server::bind_rustls(addr, config)
        .serve(app.into_make_service())
        .await
        .unwrap();
}

```

This one encodes files a bytecode so it all fits in the binary for release

```rust
use axum::{http::StatusCode, response::Html, routing::get, Router};
use axum_server::tls_rustls::RustlsConfig;
use rustls::crypto::ring::default_provider;
use std::net::SocketAddr;

async fn index() -> Result<Html<String>, StatusCode> {
    Ok(Html(include_str!("page.html").to_string()))
}

#[tokio::main]
async fn main() {
    default_provider()
        .install_default()
        .expect("Failed to install rustls crypto provider");

    let cert_bytes = include_bytes!("cert.pem").to_vec();
    let key_bytes = include_bytes!("key.pem").to_vec();

    let config = RustlsConfig::from_pem(cert_bytes, key_bytes)
        .await
        .expect("Failed to load TLS cert/key");

    let app = Router::new().route("/", get(index));
    let addr: SocketAddr = "0.0.0.0:3003".parse().unwrap();

    println!("listening on https://{addr}");
    axum_server::bind_rustls(addr, config)
        .serve(app.into_make_service())
        .await
        .unwrap();
}

```