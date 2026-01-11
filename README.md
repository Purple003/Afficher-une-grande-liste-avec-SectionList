# My Restaurant - SectionList 🍔🥗

This application displays a restaurant menu organized into sections (Appetizers, Main Dishes, Sides, Desserts) using React Native's `SectionList`.

## 🛠 Features

- **Sectioned List**: Uses `SectionList` for structured categorization of menu items.
- **Dynamic Headers**: Each category has a sticky yellow header.
- **Dual Footers**: Demonstrates both `SectionList`'s `ListFooterComponent` and a global app footer.
- **Premium Aesthetics**: Dark theme with vibrant yellow accents.

## 🚀 Getting Started

1. Navigate to the project directory:
   ```bash
   cd my-restaurant-sectionlist
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Expo server with tunneling:
   ```bash
   npx expo start --tunnel
   ```

Scan the QR code with **Expo Go**.

## 📁 Structure

- `App.js`: Main layout.
- `components/AppHeader.js`: Styled header.
- `components/AppFooter.js`: Global footer.
- `components/MenuItems.js`: Menu data and `SectionList` logic.
