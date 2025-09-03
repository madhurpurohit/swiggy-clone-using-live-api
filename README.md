# Swiggy Clone

This project is a clone of the popular food delivery service, Swiggy. It is built using modern web development technologies and aims to replicate the core functionalities of the Swiggy website.

## Features

- **Browse Restaurants:** Users can browse through a list of available restaurants.
- **Restaurant Details:** View detailed information about a specific restaurant, including its menu.
- **Search:** Search for dishes within a restaurant's menu.
- **Cart Functionality:** Add and remove items from the cart.
- **Shimmer UI:** A shimmer effect is displayed while the restaurant data is being fetched, providing a better user experience.
- **Responsive Design:** The application is designed to be responsive and work on various screen sizes.

## Technologies Used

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

## Demo Video

![Demo Video](./public/Project%20Demo%20Video.gif)

## Getting Started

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
