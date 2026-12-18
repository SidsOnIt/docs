Dependencies: 
[(serde +derive), (tokio +full), (reqwest +json)]
```rust
let deserialized = response.json::<User>().await?;
```

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let client = reqwest::Client::new();
    let response = client
        .get("http://x.x.x.x:port/struct")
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