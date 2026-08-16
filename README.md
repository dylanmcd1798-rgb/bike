# BikeForge — Bike Builder

A static interactive bike configurator built with HTML, CSS, vanilla JS, and Three.js.

## Features
- Real-world bike catalog seeded with Specialized Turbo Levo 4 Alloy (NB Grey / Smoke Gray presentation), Trek Fuel EX 8 Gen 7, Santa Cruz Hightower 4, and Giant Trance X 2.
- Stock parts auto-load when you choose a bike.
- Searchable parts library.
- Compatibility checks for wheel size, axle spacing, seatpost diameter, cockpit clamp, rotor sizing, travel, drivetrain family, and frame-specific parts.
- Live procedural 3D bike model with orbit/zoom controls and an “Explode parts” inspection mode.
- Local “Save build” using browser localStorage.

## Run
Because ES modules are used, serve the folder from a small local web server instead of opening index.html directly.

Example:

    python -m http.server 8000

Then open http://localhost:8000

No build step is required. Three.js is loaded from jsDelivr.

## Product sources
- Specialized Turbo Levo 4 Alloy: https://www.specialized.com/us/en/turbo-levo-4-alloy/p/4263412?color=5478758-4263412
- Trek Fuel family: https://www.trekbikes.com/us/en_US/fuel-gen-7/
- Santa Cruz Hightower 4 MY26: https://www.santacruzbicycles.com/en-eu/pages/product-support/hightower-4-my-26
- Giant Trance X: https://www.giant-bicycles.com/us/trance-x

The compatibility engine is a demonstration database, not a substitute for a manufacturer's exact fit chart. Check exact model year, size, axle, standards, cable routing, brake mount, crank/chainline, and clearance before purchasing parts.
