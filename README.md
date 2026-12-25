# 🌤️ Weather App

A weather application built with **HTML**, **CSS**, and **Vanilla JavaScript** as part of [The Odin Project](https://www.theodinproject.com/) curriculum.

Weather App allows users to search for a city and view its current weather conditions, including temperature, weather description, and an appropriate weather icon.

## ✨ Features

- 🔎 Search for weather information by city name.
- 🌡️ Display temperature in Celsius.
- 🌥️ Show current weather conditions and corresponding icons.
- 🎨 Dynamic background changes based on weather conditions.
- ⏳ Loading spinner while fetching weather data.
- ⚠️ Error handling for invalid city names and failed API requests.
- 📱 Simple and user-friendly interface.

## 🛠️ Built With

- **HTML5** — Application structure
- **CSS3** — Styling, Flexbox, animations, and dynamic backgrounds
- **JavaScript (ES6+)** — Application logic and DOM manipulation
- **Visual Crossing Weather API** — Weather data provider
- **Webpack** — Module bundling and development environment

## ⚙️ How It Works

The application uses the Visual Crossing Weather API to retrieve weather information.

When a user searches for a city:

1. The city name is used to construct an API request.
2. JavaScript's Fetch API sends an asynchronous request.
3. The returned JSON data is processed.
4. Temperature, weather conditions, and icons are updated dynamically.
5. The background changes according to the current weather conditions.

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm
- A Visual Crossing API key

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/yunemak/weather-app.git
   ```

2. Navigate to the project directory:

   ```bash
   cd weather-app
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Configure your API key in `src/index.js`.

   Replace the API key placeholder with your own Visual Crossing API key.

5. Start the development server:

   ```bash
   npx webpack serve --open
   ```

### Production Build

To generate a production build:

```bash
npx webpack --mode production
```

The generated files will be available in the `dist/` directory.

## 💡 What I Learned

Through this project, I practiced:

- Working with asynchronous JavaScript using `async/await`.
- Fetching and processing data from REST APIs.
- Handling JSON responses and API errors.
- Manipulating the DOM dynamically.
- Managing loading states and user feedback.
- Updating CSS classes based on API responses.
- Using Webpack for module bundling and asset management.
- Separating application logic and styling into modules.

## 🙏 Acknowledgements

- [The Odin Project](https://www.theodinproject.com/) for the curriculum and project guidelines.
- [Visual Crossing](https://www.visualcrossing.com/) for providing weather data and API access.

## 👨‍💻 Author

**Yunus Emre Ak**

B.Sc. Mathematical Engineering Student @ Istanbul Technical University

Software Development Student @ 42 Türkiye
