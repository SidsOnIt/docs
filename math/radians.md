```rust
const PI: f64 = std::f64::consts::PI;

// ─────────────────────────────────────────────
// CIRCUMFERENCE
// C = 2πR
// ─────────────────────────────────────────────

fn circumference_from_radius(radius: f64) -> f64 {
    2.0 * PI * radius
}

fn radius_from_circumference(circumference: f64) -> f64 {
    circumference / (2.0 * PI)
}


// ─────────────────────────────────────────────
// ARC LENGTH
// S = Rθ
// ─────────────────────────────────────────────

fn arc_from_radius_theta(radius: f64, theta: f64) -> f64 {
    radius * theta
}

fn radius_from_arc_theta(arc: f64, theta: f64) -> f64 {
    arc / theta
}

fn theta_from_arc_radius(arc: f64, radius: f64) -> f64 {
    arc / radius
}


// ─────────────────────────────────────────────
// SECTOR AREA
// A = ½RS
// ─────────────────────────────────────────────

fn sector_area_from_radius_arc(radius: f64, arc: f64) -> f64 {
    0.5 * radius * arc
}

fn radius_from_sector_area_arc(area: f64, arc: f64) -> f64 {
    (2.0 * area) / arc
}

fn arc_from_sector_area_radius(area: f64, radius: f64) -> f64 {
    (2.0 * area) / radius
}


// ─────────────────────────────────────────────
// RADIANS
// θ = S / R
// ─────────────────────────────────────────────

fn radians_from_arc(arc: f64, radius: f64) -> f64 {
    arc / radius
}


// ─────────────────────────────────────────────
// DEGREES ↔ RADIANS
// ─────────────────────────────────────────────

fn radians_from_degrees(degrees: f64) -> f64 {
    degrees * (PI / 180.0)
}

fn degrees_from_radians(radians: f64) -> f64 {
    radians * (180.0 / PI)
}


// ─────────────────────────────────────────────
// DIAMETER
// D = 2R
// ─────────────────────────────────────────────

fn diameter_from_radius(radius: f64) -> f64 {
    2.0 * radius
}

fn radius_from_diameter(diameter: f64) -> f64 {
    diameter / 2.0
}
```