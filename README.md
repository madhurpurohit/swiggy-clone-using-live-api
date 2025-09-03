# Swiggy Clone

This project is a feature-rich, front-end clone of Swiggy, a popular food delivery service. It is built using modern web technologies like React, Vite, and Tailwind CSS, and it leverages a live API to provide real-time restaurant data. The application replicates the core user experience of browsing restaurants, viewing detailed menus, searching for food items, and managing a shopping cart.

## Demo Video

![Demo Video](./public/Project%20Demo%20Video.gif)

## ✨ Key Features

- **Live Data:** Fetches and displays real-time restaurant information using a live API.
- **Dynamic UI:** Components dynamically render based on the API data.
- **Restaurant Discovery:** Browse a list of available restaurants on the home page.
- **Detailed View:** Click on a restaurant to see its detailed menu, ratings, and other information.
- **Search Functionality:** Instantly search for restaurants or specific dishes across the platform.
- **Cart Functionality:** Add and remove items from the cart.
- **State Management:** Utilizes Redux Toolkit for efficient and centralized state management, especially for the cart.
- **Shimmer Effects:** Implements shimmer loading screens for a better user experience while data is being fetched.
- **Responsive Design:** The layout is fully responsive and optimized for various screen sizes, from mobile to desktop.
- **Routing:** Uses React Router for seamless navigation between different pages like Home, Restaurant Details, and Cart.

## 🛠️ Tech Stack

- **Frontend:**
  - React v19
  - React Router v7 for routing
  - Redux Toolkit for state management
  - Tanstack Query for data fetching and caching
  - Tailwind CSS v4 for styling
  - Swiper for image carousels.
  - React-icon library for icons.
- **Build Tool:**
  - Vite
- **Linting & Formatting:**
  - ESLint
  - Prettier

## 🚀 Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

- Node.js (v22 or later)
- npm, yarn, or bun

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/your_username/swiggy-clone.git
   ```
2. Install NPM packages

   ```sh
   npm install
   ```

### Proxy Server Configuration (Before running the site)

To access the swiggy api documentation, first you need to go to the [Proxy-Server website](https://cors-anywhere.herokuapp.com/corsdemo) and click on the **`Request temporary access to the demo server`** button. After that you will get the data from swiggy API. Without this process this project will not work.

### Running the Application

To run the application in a development environment, use the following command:

```sh
npm run dev
```

This will start the development server at `http://localhost:5173`.

## Available Scripts

In the project directory, you can run:

- `npm run dev`: Runs the app in the development mode.
- `npm run build`: Builds the app for production to the `dist` folder.
- `npm run lint`: Lints the code using ESLint.
- `npm run preview`: Previews the production build locally.

## Project Structure

```
.
├── public
│   └── swiggy-1.svg
├── src
│   ├── api
│   ├── assets
│   ├── components
│   ├── context
│   ├── data
│   ├── Pages
│   └── utils
├── .gitignore
├── index.html
├── package.json
└── vite.config.js
```

- **`src/api`**: Contains files related to API calls.
- **`src/assets`**: Contains fonts, images, and other static assets.
- **`src/components`**: Contains reusable UI components.
- **`src/context`**: Contains the Redux store and slices for state management.
- **`src/data`**: Contains static data used in the application.
- **`src/Pages`**: Contains the main pages of the application.
- **`src/utils`**: Contains utility functions.

## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

Distributed under the MIT License. See `LICENSE` for more information.

Copyright &copy; 2025 Madhur Purohit
