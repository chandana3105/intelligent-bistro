# The Intelligent Bistro

A mobile dining app where guests browse the menu, customize dishes and build their order by chatting with an AI waiter. It is built with React Native and Expo, with a small Node.js backend.

I built it as a take-home challenge about using AI coding tools to ship good software quickly.

## What you can do

| Feature | Where to find it |
|---|---|
| Order by chatting, for example "Add two spicy chicken sandwiches and a large water" | AI Waiter tab |
| Tap a mood like "Date night" and get a suggested meal | Home tab |
| Browse the menu by category, with photos | Menu tab |
| Open any dish to see a large photo and choose options like spice level, doneness, add-ons and sauce | Tap a menu card |
| Review the cart with each customization listed, change quantities, and see tax and total | Cart tab |
| A greeting that changes with the time of day, plus a cart summary | Home tab |

The AI replies in a fixed JSON format with a message, a list of actions and a few suggestions. The app turns those actions into cart changes and gives a small haptic tap each time.

## Project layout

```
bistro/
    client/                         Expo React Native app (TypeScript)
        app/(tabs)/                 Tabs, using Expo Router's file-based routing
            index.tsx               Home: greeting, mood chips, shortcuts
            menu.tsx                Menu: dishes grouped by category with photos
            chat.tsx                The AI waiter conversation
            cart.tsx                Cart with totals and checkout
        components/
            DishDetailModal.tsx     Dish photo and customization sheet
        hooks/useChat.ts            Chat state, and applies the AI's actions to the cart
        store/cartStore.ts          Zustand cart store, keyed so variants stay separate
        utils/api.ts                parseOrder() and fetchMenu()
        assets/                     icon.png, logo-mark.png, splash.png
    server/                         Node.js and Express
        index.js                    Helmet, CORS, rate limiting and routing
        menu.js                     Menu data with images, options and prices
        routes/orders.js            POST /parse, which sends the order to the model
```

## Tech choices

| Part | Choice | Why |
|---|---|---|
| Mobile | React Native with Expo SDK 54 | One codebase for both phones, and quick testing with Expo Go |
| Navigation | expo-router | File-based tabs that work well with deep links |
| Styling | StyleSheet, LinearGradient and BlurView | Gave me the dark and gold look without pulling in a theme library |
| State | Zustand | A small global store with very little boilerplate |
| Backend | Node.js with Express 5 | Familiar and quick to set up |
| Security | helmet, cors, express-rate-limit | Standard protections for an Express API |
| AI | Anthropic's API (`claude-sonnet-4-5`) | Follows instructions closely and returns reliable structured JSON |
| Haptics | expo-haptics | A small tap whenever the cart changes |

## How the AI waiter works

The system prompt in `server/routes/orders.js` gives the model a compact version of the menu (id, name, price, category and tags), the exact JSON format to reply in, and rules for matching dishes by name or tag (so "water" can mean still or sparkling), asking when something is unclear, and staying in character as a waiter.

With each message the server also sends a short summary of the current cart, such as "Current cart: 1x Wagyu Burger", so the model can handle requests like changing or removing something.

A reply looks like this:

```json
{
  "message": "Two spicy chicken sandwiches and a large still water coming right up!",
  "actions": [
    { "type": "add", "itemId": "m1", "quantity": 2 },
    { "type": "add", "itemId": "d1", "quantity": 1, "note": "Large" }
  ],
  "suggestions": ["Add truffle fries?", "What about dessert?"]
}
```

The server fills in each action with the full menu details. The `useChat` hook on the phone then applies them to the cart (add, remove, update quantity or clear) and plays a light, medium or warning haptic.

## Running it locally

You will need Node.js 18 or newer, an Anthropic API key from console.anthropic.com, and either a phone with the Expo Go app or an emulator.

Start the backend:

```bash
cd server
npm install

echo ANTHROPIC_API_KEY=your-key-here > .env
echo PORT=3001 >> .env

npm run dev
```

The server runs on http://localhost:3001 and has a health check at `GET /health`.

Then start the app:

```bash
cd client
npm install --legacy-peer-deps
npx expo start
```

Set the API address for your setup in `client/utils/api.ts`:

| Where the app runs | `API_BASE_URL` |
|---|---|
| iOS simulator or web | `http://localhost:3001` |
| Android emulator | `http://10.0.2.2:3001` |
| A real phone with Expo Go | `http://YOUR.LAN.IP:3001` (find your IP with `ipconfig` on Windows or `ifconfig` on Mac) |

If you test on a real phone from a Windows machine, allow port 3001 through the firewall:

```powershell
New-NetFirewallRule -DisplayName "Bistro Server" -Direction Inbound -LocalPort 3001 -Protocol TCP -Action Allow
```

Then scan the QR code from the Expo dev server with Expo Go.

## Look and feel

- Background: `#1A1008`, a warm espresso, fading to `#0D0804`
- Main accent: `#D4A853`, gold
- Cards: `#211508` with subtle `#2A1E10` borders
- Text: `#F0E8D8`, cream
- Secondary text: `#8A7050`, a dusty gold

The logo is a simple crossed fork and knife, in three versions: `assets/icon.png` for the home screen icon, `assets/logo-mark.png` in gold on a transparent background for use inside the app, and `assets/splash.png` for the launch screen.

## API

| Endpoint | Method | What it does |
|---|---|---|
| `/api/orders/menu` | GET | The full menu grouped by category, with images and options |
| `/api/orders/parse` | POST | Takes `{ message, cartContext[] }` and returns `{ message, actions[], suggestions[] }` |
| `/health` | GET | Health check |

The `/api/orders` endpoints are limited to 30 requests per minute per IP address.

## How I built it

I worked with an AI coding assistant as a pair programmer throughout. It helped me:

- Set up the whole app structure from the challenge brief in one session
- Refine the UI by checking screenshots from my phone, which is how I fixed the tab bar overlapping content, broken emoji characters and the splash screen setup
- Debug the development environment, including environment variables not loading as expected on Windows, firewall rules for testing on a real phone, and an Expo SDK version mismatch
- Create the icon, logo and splash images with code, since I didn't have a design tool set up

## What I would add next

- Let the AI handle customizations directly, so "medium-rare Wagyu burger with bacon" goes through the same logic as the dish detail screen
- Save orders properly. Checkout currently just shows an alert, so it needs a database and an order status screen
- Show dish photos inside the chat when the AI recommends something
- Pull to refresh in the chat, with older messages summarized
- A tablet layout. The app is designed for iPhone first, and a tablet would work better with a list on one side and details on the other

## License

Built for evaluation. Feel free to read it, learn from it and fork it.
