```rust
use axum::{
    Json, Router,
    extract::Path,
    http::StatusCode,
    routing::{get, post},
};

use chrono::Local;

use serde::{Deserialize, Serialize};

use uuid::Uuid;

#[derive(Serialize, Deserialize)]
struct User {
    name: String,
    age: u8,
    email: String,
}
//------end imports

#[tokio::main]
async fn main() {
    let _listener: tokio::net::TcpListener = tokio::net::TcpListener::bind("0.0.0.0:3000")
        .await
        .expect("failed to bind to port 3000");

    let _router: axum::Router = axum::Router::new()
        .route("/add/{num1}/{num2}", get(add))
        .route("/get-time", get(get_time))
        .route("/struct", get(send_struct));

    axum::serve(_listener, _router)
        .await
        .expect("failed to serve app");
}

async fn get_time() -> String {
    println!("get_time was run!!");
    let now = Local::now();
    now.format("%A %I:%M:%S %p").to_string()
}

async fn add(Path((num1, num2)): Path<(i64, i64)>) -> String {
    println!("{} + {} = {}", num1, num2, num1 + num2);
    format!("{} + {} = {}", num1, num2, num1 + num2)
}

async fn send_struct() -> Json<User> {
    let me = User {
        name: "lili".to_string(),
        age: 31,
        email: "lilithspeer@gmail.com".to_string(),
    };

    Json(me)
}

```