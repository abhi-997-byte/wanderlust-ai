<div align="center">
  <img src="public/logo-512.png" alt="Wanderlust AI logo" width="128" />
  <h1>Wanderlust AI</h1>
  <p><strong>Your AI-powered travel planner and intelligent travel companion.</strong></p>
  <p>
    Plan personalized trips, explore curated destinations, visualize routes, manage travel budgets,
    and refine itineraries with an AI assistant — all from one place.
  </p>
  <p>
    <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white" alt="Express" />
    <img src="https://img.shields.io/badge/Firebase_Auth-12-FFCA28?logo=firebase&logoColor=black" alt="Firebase Authentication" />
    <img src="https://img.shields.io/badge/Google_Gemini-Integrated-8E75B2?logo=googlegemini&logoColor=white" alt="Google Gemini" />
  </p>
</div>

---

## Overview

**Wanderlust AI** is a full-stack travel-planning web application designed to make trip planning more personal, organized, and convenient. Travelers can enter a destination, trip duration, budget, group size, travel style, and interests to generate a structured day-by-day travel plan.

The application combines a React and TypeScript interface with an Express backend, Gemini-powered itinerary generation, curated Odisha destination data, Firebase Authentication, and interactive maps. It also provides hotel and restaurant recommendations, estimated budget breakdowns, weather and travel notes, saved-trip controls, sharing options, and an AI travel assistant with browser-based voice interaction.

The project supports two itinerary paths:

- **AI-assisted planning:** When `GEMINI_API_KEY` is configured and the relevant Gemini tools are available, the backend requests a structured itinerary using Gemini with Google Maps grounding.
- **Local fallback planning:** When Gemini is unavailable, the backend uses its built-in Odisha destination presets where a matching destination exists, or a universal template-based itinerary generator for other destinations.

> **Important:** Recommendations, prices, opening times, weather, traffic, and safety notes should be verified before making real travel decisions. The application is a planning assistant, not a booking provider or a source of guaranteed live travel information.

## Key Features

### 1. Personalized trip generation

Create a trip plan using:

- Destination and trip duration (the planner UI supports up to 14 days).
- Total budget and preferred currency.
- Travel style, such as Budget, Backpacker, Luxury, Family, Solo, Honeymoon, Friends, Adventure, Religious, Foodie, or Photography.
- Group size and selected interests.
- Optional notes to provide additional preferences.

The generated itinerary can include day themes, activity schedules, estimated durations and costs, location coordinates, crowd-level labels, photo suggestions, hotel choices, restaurant suggestions, and a trip-level budget summary.

### 2. Curated Odisha destination library

The project includes destination databases and preset itinerary builders for **30 Odisha districts**:

Balasore, Angul, Balangir, Bargarh, Bhadrak, Boudh, Cuttack, Dhenkanal, Deogarh, Gajapati, Ganjam, Jagatsinghpur, Jajpur, Jharsuguda, Kalahandi, Kandhamal, Kendrapara, Kendujhar, Khordha, Koraput, Malkangiri, Mayurbhanj, Nabarangpur, Nayagarh, Nuapada, Puri, Rayagada, Sambalpur, Subarnapur, and Sundargarh.

These curated records are used by the local fallback path when Gemini is not configured. Destination aliases are also recognized for several districts and local attractions.

### 3. Interactive itinerary map

- View activity markers for the selected day or the complete trip.
- Switch map filters between daily activities, hotels, restaurants, and all stops.
- View the planned sequence of locations on a map.
- Open supported locations through Google Maps navigation links.
- Map tiles are rendered with **Leaflet and OpenStreetMap**.

### 4. Hotel and restaurant recommendations

- Browse hotel recommendations with ratings, prices, amenities, location details, and an AI match score when those fields are present in the itinerary.
- Select a preferred hotel from the available recommendations.
- Explore restaurant suggestions, cuisine types, vegetarian information, local specialties, and estimated price ranges.
- Open map links for listed places.

### 5. Smart budget planner

Review the estimated trip budget across categories such as:

- Accommodation
- Food
- Transportation
- Tickets and activities
- Shopping
- Emergency allowance

The budget view compares the estimated total with the target budget and displays money-saving suggestions and optional upgrade ideas when supplied by the itinerary data.

### 6. AI travel assistant and FAQ knowledge base

The floating travel assistant can help answer travel questions and make itinerary changes.

- Ask questions about a destination or the current itinerary.
- Request adjustments such as budget reduction or activity changes.
- Use the built-in FAQ knowledge base, which contains 500 question-and-answer entries.
- With Gemini configured, the assistant uses Gemini and Google Search grounding for supported requests.
- Without Gemini, it falls back to FAQ matching and rule-based responses or modifications.

### 7. Voice interaction

The assistant includes browser-based speech features:

- Speech-to-text input through the Web Speech API where supported by the browser.
- Text-to-speech responses through the browser's Speech Synthesis API.
- Voice availability and quality depend on the browser, operating system, installed voices, and microphone permissions.

### 8. Authentication

Firebase Authentication is used for:

- Email and password registration.
- Email verification during registration and sign-in.
- Google sign-in through a popup.
- Authentication-state monitoring and sign-out.

### 9. Saved trips and sharing

- Bookmark the currently displayed itinerary.
- Open or remove saved trips from the Saved Trips section.
- Copy a trip summary for sharing.
- Open a pre-filled WhatsApp message with itinerary details.
- Use the browser print flow to print or save a printable copy as PDF.

**Current limitation:** Saved trips are held in application memory. They are not currently synchronized to Firestore or another persistent database, so newly saved trips may be lost after a page refresh.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite 6 |
| Styling and UI | Tailwind CSS 4, Lucide React, Motion |
| Backend | Node.js, Express 4, TypeScript (tsx) |
| AI integration | Google GenAI SDK (`@google/genai`), Gemini |
| Grounding tools | Gemini Google Maps grounding for itinerary generation; Google Search grounding for assistant requests |
| Authentication | Firebase Authentication |
| Interactive maps | Leaflet, React Leaflet, OpenStreetMap tiles |
| Build tooling | Vite, esbuild, TypeScript |

---

## Application Architecture

```mermaid
flowchart TD
    U[Traveler] --> UI[React + TypeScript Frontend]
    UI --> FORM[Trip Preferences Form]
    UI --> MAP[Leaflet Map + OpenStreetMap]
    UI --> AUTH[Firebase Authentication]
    UI --> ASSIST[AI Travel Assistant]
    FORM --> API[Express API Server]
    ASSIST --> API
    API --> GEMINI[Gemini API]
    GEMINI --> GM[Google Maps Grounding]
    GEMINI --> SEARCH[Google Search Grounding]
    API --> DATA[Curated Odisha Destination Data]
    API --> FAQ[500-entry FAQ Knowledge Base]
    API --> FALLBACK[Universal Itinerary Fallback]
    API --> UI
```

### Itinerary generation flow

1. The traveler completes the trip form.
2. The React frontend sends the preferences to `POST /api/generate-itinerary`.
3. The Express server checks whether a Gemini API key is available.
4. If Gemini is available, the server requests a structured itinerary using the configured Google Maps grounding tool.
5. If Gemini is unavailable, the server attempts to use a matching Odisha destination preset; otherwise, it uses the universal local itinerary generator.
6. The server returns the itinerary and a source indicator (`ai` or `preset`).
7. The frontend renders the itinerary, map, hotel and restaurant sections, budget planner, and export options.

---

## Getting Started

### Prerequisites

Install the following before running the project:

- **Node.js 20 or later** (recommended).
- npm (included with Node.js).
- A Firebase project for authentication features.
- A Google Gemini API key for Gemini-powered planning and assistant responses.

The application can still run without a Gemini key because local itinerary and assistant fallbacks are included.

### 1. Get the project

Download the repository or clone it from your Git hosting provider, then open a terminal in the project directory.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure the Gemini API key

Create a Gemini API key through [Google AI Studio](https://aistudio.google.com/app/apikey).

The server reads `GEMINI_API_KEY` from the process environment. Set it in the same terminal session before starting the app.

**Windows PowerShell:**

```powershell
$env:GEMINI_API_KEY = "YOUR_GEMINI_API_KEY"
npm run dev
```

**macOS / Linux:**

```bash
export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
npm run dev
```

The repository also includes `.env.example` as a reference for environment configuration. The current `server.ts` entry point reads `process.env` directly and does not call `dotenv.config()` itself; therefore, simply creating a `.env` file will not automatically load the key in a local run. Use the terminal commands above or configure the variable through your hosting platform's secret/environment-variable settings.

`APP_URL` is present in the example environment file for hosted AI Studio deployments, but the current application server does not read it directly.

### 4. Start the development server

```bash
npm run dev
```

Open the application at:

```text
http://localhost:3000
```

The development server is started by `tsx server.ts`. The Express server hosts the API and connects Vite middleware for frontend development.

### 5. Configure Firebase Authentication

The Firebase web-app configuration is located in:

```text
src/lib/firebase.ts
```

To use your own Firebase project:

1. Create or select a project in the [Firebase Console](https://console.firebase.google.com/).
2. Register a Web App and copy its Firebase configuration into `src/lib/firebase.ts`.
3. Open **Authentication → Sign-in method**.
4. Enable **Email/Password** and **Google** providers.
5. Add your local development domain and deployed domain to the Firebase Authorized Domains list.
6. Confirm that email verification and the Google sign-in popup work in your environment.

The project currently uses Firebase Authentication; it does not configure Firestore for persistent trip storage.

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the Express server with Vite development middleware. |
| `npm run build` | Builds the frontend with Vite and bundles the server with esbuild. |
| `npm start` | Starts the bundled production server from `dist/server.cjs`. |
| `npm run lint` | Runs the TypeScript compiler in no-emit mode (`tsc --noEmit`). |

### Production build

```bash
npm run build
npm start
```

The server listens on port `3000` in the current implementation. Configure your hosting platform to route traffic to that port and provide `GEMINI_API_KEY` through its environment or secret manager when Gemini functionality is required.

---

## API Reference

The Express API is implemented in `server.ts` and is served from the same origin as the frontend.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/health` | Returns server status, Gemini key configuration status, and a timestamp. |
| `POST` | `/api/generate-itinerary` | Generates an itinerary using Gemini or the local fallback engine. |
| `GET` | `/api/faq` | Returns the FAQ knowledge base. |
| `GET` | `/api/faq/search?q=<query>` | Searches for a matching FAQ answer. |
| `POST` | `/api/assistant-edit` | Answers an assistant request and returns an updated itinerary object. |
| `GET` | `/api/destination-database/<district>` | Returns a configured district database for the supported Odisha destinations listed above. |

### `POST /api/generate-itinerary`

Example request body:

```json
{
  "destination": "Puri, Odisha",
  "durationDays": 3,
  "totalBudget": 15000,
  "currency": "INR",
  "travelStyle": "Budget",
  "interests": [
    "Religious Places",
    "Local Food",
    "Photography",
    "Historical Sites"
  ],
  "groupSize": 2,
  "notes": "Prefer local food and relaxed sightseeing."
}
```

`destination` is required. The server supplies defaults for optional fields when they are omitted.

Example response shape:

```json
{
  "trip": {
    "id": "trip-example",
    "destination": "Puri, Odisha",
    "durationDays": 3,
    "days": [],
    "hotels": [],
    "restaurants": [],
    "budgetSummary": {},
    "weatherForecast": {},
    "trafficNote": "",
    "safetyInfo": ""
  },
  "source": "ai"
}
```

The `source` value indicates whether the itinerary came from the Gemini path (`ai`) or the local fallback (`preset`). The actual `trip` object contains the itinerary fields defined in `src/types.ts`.

### `POST /api/assistant-edit`

Example request body:

```json
{
  "currentTrip": {
    "id": "trip-example",
    "destination": "Puri, Odisha"
  },
  "userPrompt": "Can you reduce the estimated budget?"
}
```

The real request should contain the complete current trip object. The endpoint returns:

```json
{
  "reply": "Assistant response",
  "updatedTrip": {},
  "sources": []
}
```

### Destination database endpoints

The backend exposes dedicated endpoints for the 30 Odisha district datasets. Several endpoints also accept destination aliases, such as `keonjhar` for Kendujhar, `bhubaneswar` for Khordha, and local place names associated with Puri and other districts.

---

## Project Structure

```text
wanderlust-ai/
│
├── public/                         # Logos, icons, thumbnails, and web app assets
│
├── src/
│   ├── assets/images/              # Project image assets
│   │
│   ├── components/                 # Reusable React UI components
│   │   ├── HeroSection.tsx
│   │   ├── TripGeneratorForm.tsx
│   │   ├── ItineraryView.tsx
│   │   ├── InteractiveMapView.tsx
│   │   ├── HotelSection.tsx
│   │   ├── RestaurantSection.tsx
│   │   ├── SmartBudgetPlanner.tsx
│   │   ├── LiveWeatherCard.tsx
│   │   ├── SavedTripsView.tsx
│   │   ├── AIAssistantChatbot.tsx
│   │   ├── AuthModal.tsx
│   │   └── RoutePlanExportModal.tsx
│   │
│   ├── data/
│   │   ├── sampleDestinations.ts    # Odisha destination records and itinerary builders
│   │   └── faqKnowledgeBase.ts      # FAQ content and matching logic
│   │
│   ├── lib/
│   │   └── firebase.ts             # Firebase app and Authentication setup
│   │
│   ├── services/
│   │   └── api.ts                  # Frontend API request functions
│   │
│   ├── App.tsx                     # Main application and page state
│   ├── main.tsx                    # React application entry point
│   ├── index.css                   # Global styles
│   └── types.ts                    # Shared TypeScript types
│
├── .env.example                    # Environment variable reference
├── .gitignore
├── index.html                      # Page metadata and app shell
├── package.json
├── server.ts                       # Express API and Gemini integration
├── tsconfig.json
├── vite.config.ts
└── README.md
```

---

## Important Implementation Notes

The following details describe the current repository and should be considered before presenting the application as a production travel service.

| Area | Current implementation |
|---|---|
| Itinerary generation | Gemini with Google Maps grounding when configured; otherwise district presets or a universal local fallback. |
| Odisha coverage | Curated local destination records and preset builders for 30 districts. |
| Custom destinations without Gemini | Uses a generic local itinerary fallback. Some location names and coordinates in this fallback are illustrative and should not be treated as verified places. |
| Map display | Leaflet with OpenStreetMap tiles; Google Maps is opened through external navigation/search links. |
| Weather | Displays values included in the itinerary/preset data. There is no dedicated live weather API integration in the current code. |
| Traffic | Displays the itinerary's traffic note. There is no independent live traffic feed in the current code. |
| Budget | Provides estimates and planning breakdowns, not live quotes or confirmed booking prices. Currency selection changes display/itinerary currency but does not connect to a live foreign-exchange service. |
| Saved trips | Held in React application state; not currently persisted to a database or browser storage. |
| Authentication | Firebase Authentication is implemented; user trip records are not synchronized to Firestore. |
| Hotel/restaurant details | Supplied by Gemini output or local destination records; confirm availability, opening hours, prices, and details directly with providers. |

---

## Security and Deployment Checklist

Before making the application publicly available:

- Keep `GEMINI_API_KEY` on the server and store it in the deployment platform's secret manager. Never expose it through frontend code or commit it to Git.
- Review Firebase Authorized Domains and enable only the authentication providers you intend to support.
- Treat Firebase web configuration as client-side configuration, not as an authorization mechanism. Apply appropriate Firebase API restrictions and project security settings.
- Add persistence and access controls before storing user trips or personal information in a database.
- Add server-side request validation, rate limiting, and abuse protection to the public API endpoints.
- Verify AI-generated place details, coordinates, ratings, prices, hours, weather, traffic, and safety information before relying on them.
- Review third-party service terms and attribution requirements, including OpenStreetMap tile usage.
- Add a `LICENSE` file before publishing the repository with explicit reuse or contribution permissions. No license file is included in the supplied project archive.

---

## Future Enhancements

Potential next steps for evolving Wanderlust AI include:

- Persistent saved trips using Firestore or another database.
- User-specific profiles, preferences, and trip history.
- Dedicated live weather and traffic data integrations.
- Verified hotel and restaurant availability and booking integrations.
- Stronger validation of AI output and destination coordinates.
- Automated tests for itinerary generation, API routes, and budget calculations.
- More deployment configuration, observability, and API rate limiting.
- Accessibility improvements and additional language support for the voice assistant.

---

## Contributing

Contributions are welcome. A practical workflow is:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feat/your-feature`.
3. Make focused changes and run `npm run lint` and `npm run build`.
4. Commit with a clear message: `git commit -m "feat: add your feature"`.
5. Push the branch and open a Pull Request describing the change and any relevant screenshots or test notes.

Please avoid committing API keys, credentials, build output, or local environment files.

---

## Acknowledgements

Wanderlust AI is built with the open-source React, TypeScript, Vite, Express, Leaflet, and OpenStreetMap ecosystems, and integrates Google Gemini and Firebase services for supported features.

<div align="center">
  <p><strong>Wanderlust AI — Plan thoughtfully. Explore freely.</strong></p>
</div>
