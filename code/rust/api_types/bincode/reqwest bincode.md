```rust
use anyhow;
use reqwest;
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Clone)]
struct User {
    name: String,
    age: u8,
}

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let client = reqwest::Client::new();
    let response = client
        .get("http://10.1.0.36:3000/bin") // Use your Proxmox VM IP
        .send()
        .await?;

    let bytes = response.bytes().await?;

    let deser: User = bincode::deserialize(&bytes).expect("bindeser failed");

    println!("{} is {} years old", deser.name, deser.age);
    Ok(())
}
```

