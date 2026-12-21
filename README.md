# Burger1

<p align="center">
  <img src="Burger1/Assets.xcassets/AppIcon.appiconset/burger5.jpg" alt="Burger1 App Icon" width="128" style="border-radius: 22%;" />
</p>

A multiplatform **SwiftUI** app for **iOS (16.0+)** and **macOS (12.3+)** that lets users browse, reorder, add, remove, and inspect a menu of sandwiches and burgers with zoomable photos and spicy indicators.

> Built with Swift 5.0 and Xcode (bundle identifier: `kreier.Burger1`, version `1.0`).

## Features

- **Sandwich List** — Displays each item with a rounded thumbnail, name, ingredient count, and a total count footer (`NavigationView` + `List`).
- **Detail View** — Tap any row to open `SandwichDetail` with a full-size photo.
- **Tap-to-Zoom** — Tap the sandwich image in the detail view to smoothly toggle between `.fit` and `.fill` aspect modes.
- **Spicy Indicator** — Items marked `isSpicy = true` display an animated red/yellow **Spicy** banner (`flame.fill`) at the bottom when not zoomed in.
- **Add, Reorder & Delete** — Toolbar **Add** button appends a new sandwich (`Patty melt`); supports drag-to-reorder (`.onMove`), swipe-to-delete (`.onDelete`), and **Edit** mode on iOS (`EditButton`).
- **Cross-Platform** — Targets iPhone, iPad, and macOS (`App Sandbox` + read-only user-selected files entitlements configured in [Burger1.entitlements](Burger1/Burger1.entitlements)).

## Menu Gallery

All 12 active menu items defined in `testData` ([Sandwich.swift](Burger1/Sandwich.swift)):

| Preview | Name | Ingredients | Spicy |
| :---: | :--- | :---: | :---: |
| <img src="Burger1/Sandwiches.xcassets/Avocado%20Crepe-Thumbnail.imageset/Avocado%20Crepe%402.jpg" alt="Avocado Crepe" width="64" /> | Avocado Crepe | 3 | No |
| <img src="Burger1/Sandwiches.xcassets/California%20Quinoa%20Burger-Thumbnail.imageset/California%20Quinoa%20Burger-Thumbnail%403x.jpg" alt="California Quinoa Burger" width="64" /> | California Quinoa Burger | 5 | No |
| <img src="Burger1/Sandwiches.xcassets/Caprese-Thumbnail.imageset/Caprese-Thumbnail%403x.jpg" alt="Caprese" width="64" /> | Caprese | 4 | No |
| <img src="Burger1/Sandwiches.xcassets/Double%20Wrap%20Bean%20Tacos-Thumbnail.imageset/Double%20Wrap%20Bean%20Tacos-Thumbnail%403x.jpg" alt="Double Wrap Bean Tacos" width="64" /> | Double Wrap Bean Tacos | 7 | Spicy |
| <img src="Burger1/Sandwiches.xcassets/Egg%20%26%20Ham%20Openface-Thumbnail.imageset/Egg%20%26%20Ham%20Openface-Thumbnail%403x.jpg" alt="Egg &amp; Ham Openface" width="64" /> | Egg & Ham Openface | 3 | No |
| <img src="Burger1/Sandwiches.xcassets/Green%20Goddess%20Pita-Thumbnail.imageset/Green%20Goddess%20Pita-Thumbnail%403x.jpg" alt="Green Goddess Pita" width="64" /> | Green Goddess Pita | 4 | No |
| <img src="Burger1/Sandwiches.xcassets/Grilled%20White%20Cheese-Thumbnail.imageset/Grilled%20White%20Cheese-Thumbnail%403x.jpg" alt="Grilled White Cheese" width="64" /> | Grilled White Cheese | 3 | No |
| <img src="Burger1/Sandwiches.xcassets/Northern%20Soul%20Grilled%20Cheese-Thumbnail.imageset/Northern%20Soul%20Grilled%20Cheese-Thumbnail%403x.jpg" alt="Northern Soul Grilled Cheese" width="64" /> | Northern Soul Grilled Cheese | 5 | Spicy |
| <img src="Burger1/Sandwiches.xcassets/Sweet%20Chilli%20Veggie%20Mince%20Wrap-Thumbnail.imageset/Sweet%20Chilli%20Veggie%20Mince%20Wrap%202.jpg" alt="Sweet Chilli Veggie Mince Wrap" width="64" /> | Sweet Chilli Veggie Mince Wrap | 8 | No |
| <img src="Burger1/Sandwiches.xcassets/Toasted%20Ham%20and%20Cheese-Thumbnail.imageset/Toasted%20Ham%20and%20Cheese-Thumbnail%403x.jpg" alt="Toasted Ham and Cheese" width="64" /> | Toasted Ham and Cheese | 3 | No |
| <img src="Burger1/Sandwiches.xcassets/Triple%20Meat%20%26%20Cheese-Thumbnail.imageset/Triple%20Meat%20%26%20Cheese-Thumbnail%403x.jpg" alt="Triple Meat &amp; Cheese" width="64" /> | Triple Meat & Cheese | 6 | Spicy |
| <img src="Burger1/Sandwiches.xcassets/Vegan%20Blackbean%20Burger-Thumbnail.imageset/Vegan%20Blackbean%20Burger-Thumbnail%403x.jpg" alt="Vegan Blackbean Burger" width="64" /> | Vegan Blackbean Burger | 5 | Spicy |

There is also an image asset for **Patty Melt** (commented out in `testData` and used by the **Add** button action).

<p align="center">
  <img src="Burger1/Sandwiches.xcassets/Patty%20Melt-Thumbnail.imageset/Patty%20Melt-Thumbnail%403x.jpg" alt="Patty Melt" width="96" />
</p>

## Requirements

- Xcode 14 or later (macOS)
- iOS 16.0+ / iPadOS 16.0+ or macOS 12.3+
- Swift 5.0

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/kreier/Burger1.git
   cd Burger1
   ```
2. Open the Xcode project:
   ```bash
   open Burger1.xcodeproj
   ```
3. Select the **Burger1** scheme and choose an iOS Simulator, connected iOS device, or **My Mac** as the run destination.
4. Update the Signing Team in *Signing & Capabilities* if building for a physical device.
5. Press **Run** (`Cmd + R`).

## Project Structure

```text
Burger1/
├── Burger1App.swift         # App entry point (@main)
├── ContentView.swift        # Main sandwich list, toolbar actions, and SandwichCell
├── SandwichDetail.swift     # Detail view with tap-to-zoom and spicy banner
├── Sandwich.swift           # Sandwich model and testData fixture (12 items)
├── SandwichStore.swift      # ObservableObject store and testStore instance
├── Burger1.entitlements     # macOS App Sandbox & read-only file entitlements
├── Assets.xcassets/         # App icon (burger5.jpg) and AccentColor
├── Sandwiches.xcassets/     # Full-size & thumbnail photos for 13 items
└── Preview Content/         # Xcode SwiftUI preview assets
Burger1Tests/
└── Burger1Tests.swift       # Unit test target (default XCTest template)
Burger1UITests/
├── Burger1UITests.swift     # UI test target (default XCTest template)
└── Burger1UITestsLaunchTests.swift
```

## Notes from the Codebase

- **Unused `@StateObject` in `Burger1App.swift`**: `Burger1App` declares `@StateObject private var store = SandwichStore()`, but currently passes the global `testStore` into `ContentView(store: testStore)`.
- **Asset Name Casing for `Patty Melt`**: `ContentView.makeSandwich()` adds `Sandwich(name: "Patty melt", ingredientCount: 3)` with a lowercase `m`, while the asset sets in `Sandwiches.xcassets` are named `Patty Melt` and `Patty Melt-Thumbnail` (capital `M`). On case-sensitive environments or strict asset lookups, the newly added row may not find its image.
- **Duplicate `Contents 2.json` Files**: Several image sets inside `Burger1/Sandwiches.xcassets/` contain `Contents 2.json` alongside `Contents.json` (typical of iCloud Drive sync conflicts) and can be cleaned up if desired.
- **Tests**: `Burger1Tests` and `Burger1UITests` currently contain the default Xcode template tests.

## GitHub Pages

This repository includes a GitHub Actions workflow ([.github/workflows/pages.yml](.github/workflows/pages.yml)) that builds this documentation with Jekyll and deploys it to GitHub Pages on every push to `main`.

To enable it on GitHub: go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.

## Credits

Created by Matthias Kreier (October 2022), following Apple's SwiftUI *Sandwiches* sample tutorial structure.
