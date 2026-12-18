```sh
cargo install esp-generate espflash espup
```
- extensa support
```sh
espup install
```

-restart terminal
---
Make project: (on first run it will ask you to install one more dependency, it does it for you)
```sh
esp-generate --chip esp32c3 my-button-led
```

```rust
//main.rs
#![no_std]
#![no_main]

// Add this line:
esp_bootloader_esp_idf::esp_app_desc!();
use my_button_led::AppHardware;
mod app;

#[esp_rtos::main]
async fn main(_spawner: embassy_executor::Spawner) -> ! {
    let p = esp_hal::init(esp_hal::Config::default());
    let _io = esp_hal::gpio::Io::new(p.IO_MUX);

    let hw = AppHardware {
        d0: p.GPIO2,
        d1: p.GPIO3,
        d2: p.GPIO4,
        d3: p.GPIO5,
        d4: p.GPIO6,
        d5: p.GPIO7,
        d6: p.GPIO21,
        d7: p.GPIO20,
        d8: p.GPIO8,
        d9: p.GPIO9,
        d10: p.GPIO10,
    };

    app::run(hw).await;
}

// This must be at the top level of the file
#[panic_handler]
fn panic(_: &core::panic::PanicInfo) -> ! {
    loop {}
}

```

```rust
//app.rs
use crate::AppHardware;
use esp_hal::delay::Delay;
use esp_hal::gpio::{Level, Output, OutputConfig}; // Import the blocking delay

pub async fn run(hw: AppHardware<'static>) -> ! {
    let mut led = Output::new(hw.d0, Level::Low, OutputConfig::default());
    let delay = Delay::new(); // Direct hardware clock access

    loop {
        led.toggle();
        delay.delay_millis(50); // This blocks the CPU, no executor needed
    }
}

```

```rust
//lib.rs
#![no_std]
pub struct AppHardware<'d> {
    pub d0: esp_hal::peripherals::GPIO2<'d>,
    pub d1: esp_hal::peripherals::GPIO3<'d>,
    pub d2: esp_hal::peripherals::GPIO4<'d>,
    pub d3: esp_hal::peripherals::GPIO5<'d>,
    pub d4: esp_hal::peripherals::GPIO6<'d>,
    pub d5: esp_hal::peripherals::GPIO7<'d>,
    pub d6: esp_hal::peripherals::GPIO21<'d>,
    pub d7: esp_hal::peripherals::GPIO20<'d>,
    pub d8: esp_hal::peripherals::GPIO8<'d>,
    pub d9: esp_hal::peripherals::GPIO9<'d>,
    pub d10: esp_hal::peripherals::GPIO10<'d>,
}

```

```rust
//Cargo.toml
[package]
edition      = "2024"
name         = "my-button-led"
rust-version = "1.88"
version      = "0.1.0"

[[bin]]
name = "my-button-led"
path = "./src/main.rs"

[dependencies]
esp-hal = { version = "~1.1.0", features = ["esp32c3", "unstable"] }

esp-rtos = { version = "0.3.0", features = ["embassy", "esp32c3"] }

esp-bootloader-esp-idf = { version = "0.5.0", features = ["esp32c3"] }

embassy-executor = { version = "0.10.0", features = [] }
embassy-time     = "0.5.0"

critical-section = "1.2.0"
static_cell      = "2.1.1"


# For fine tuning these settings, please refer to https://doc.rust-lang.org/cargo/reference/profiles.html
[profile.dev]
# The default debug profile is too slow and too big for resource-constrained devices.
# Always build with some optimizations enabled.
opt-level = "s"

[profile.release]
codegen-units = 1     # LLVM can perform better optimizations using a single thread
debug         = 2     # prefer slower builds but better debugging experience
lto           = 'fat'
opt-level     = 's'

```