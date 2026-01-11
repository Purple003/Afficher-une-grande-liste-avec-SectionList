# My Restaurant - SectionList 

This application displays a restaurant menu organized into sections (Appetizers, Main Dishes, Sides, Desserts) using React Native's `SectionList`.

##  Features

- **Sectioned List**: Uses `SectionList` for structured categorization of menu items.
- **Dynamic Headers**: Each category has a sticky yellow header.
- **Dual Footers**: Demonstrates both `SectionList`'s `ListFooterComponent` and a global app footer.
- **Premium Aesthetics**: Dark theme with vibrant yellow accents.

##  Getting Started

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
<img width="540" height="1200" alt="image" src="https://github.com/user-attachments/assets/f7567be5-37d1-4272-93bd-f86fabfe1e3a" />
<img width="540" height="1200" alt="image" src="https://github.com/user-attachments/assets/bc18cb1e-c5b4-4fdd-abb6-5eedac08850b" />
<img width="1495" height="941" alt="image" src="https://github.com/user-attachments/assets/43a30186-4d0e-4170-8b1c-5faf45b0f7eb" />


##  Structure

- `App.js`: Main layout.
- `components/AppHeader.js`: Styled header.
- `components/AppFooter.js`: Global footer.
- `components/MenuItems.js`: Menu data and `SectionList` logic.
