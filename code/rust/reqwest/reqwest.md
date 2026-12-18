```shell
cargo add serde --features derive
cargo add tokio --features full
cargo add reqwest --features json
```

```rust
let deser = response.json::<User>().await?;
```

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let client = reqwest::Client::new();
    let response = client
        .get("http://10.1.0.36:3000/struct") // Use your Proxmox VM IP
        .send()
        .await?;

    let deser = response.json::<User>().await?;

    println!(
        "STRUCT RECIEVED!!!\n-----\nNAME: {}\nAGE: {}\nEMAIL: {}",
        deser.name, deser.age, deser.email
    );
    Ok(())
}
```
>>.get()
>>.post()
>>.put()
>>.patch()
>>.delete()
>>.query()