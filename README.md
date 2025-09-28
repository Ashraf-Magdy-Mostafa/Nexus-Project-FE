

# 🛒 Nexus Frontend — Modern E-Commerce React App

## Overview

This is the **frontend** for the Nexus Project: a modern, responsive e-commerce web application built with React, Vite, TypeScript, Redux Toolkit (or Context API), and TailwindCSS. It features a dynamic product catalog, authentication, cart management, and a professional UI/UX.

---

## Features

- 🔐 Authentication (Login/Register/Logout with JWT)
- 🛍️ Dynamic product catalog: categories, search, sort, filter
- 🛒 Cart management with live updates & animated drawer
- 📱 Responsive, modern UI/UX (desktop & mobile)
- 🔄 Pagination & infinite scroll
- ⏳ Loading spinners, smooth transitions, and hover effects

---

## Tech Stack

- **React** (with Vite)
- **TypeScript**
- **Redux Toolkit** or **React Context API** (state management)
- **TailwindCSS** (styling)
- **Axios** or Fetch (API calls)

---

## Getting Started

### 1. Clone the Repo

```bash
git clone https://github.com/Ashraf-Magdy-Mostafa/Nexus-project.git
cd Nexus-project/Front-end
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run Locally

```bash
npm run dev
```

- App runs at: [http://localhost:5173](http://localhost:5173)
- Make sure the backend API is running (see backend instructions)

---

## Project Structure

```
Front-end/
├── src/
│   ├── components/    # UI components (Header, Controls, ProductCard, etc.)
│   ├── store/         # Redux slices or context providers (auth, products, cart, ui)
│   ├── screens/       # Main app screens (Login, Register, Checkout, etc.)
│   ├── lib/           # API utilities
│   ├── hooks/         # Custom hooks
│   └── App.tsx        # Main entry point
└── ...
```

---

## API Integration

- All product, auth, and cart data is fetched from the backend API (see `/src/lib/api.ts` or `/src/lib/http.ts`).
- Update the API base URL in your API utility files if needed.

---

## UI/UX Highlights

- Clean, professional design with TailwindCSS
- Animated cart drawer, product card hover effects
- Mobile-first responsive layouts
- Accessible forms and navigation

---

## Deployment

- Ready for deployment to **Vercel** or **Netlify**
- To build for production:

```bash
npm run build
```

---

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

---

## License

MIT License. Free to use, modify, and share.

---

## Author

Developed by [Ashraf Magdy Mostafa](https://github.com/Ashraf-Magdy-Mostafa) as part of ALX Project Nexus — September 2025.
