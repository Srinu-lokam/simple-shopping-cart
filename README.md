# 🛒 Simple Shopping Cart

A minimal e-commerce site built with **Node.js (backend)** and **Vanilla JavaScript/HTML/CSS (frontend)**.  
Users can browse products, add them to a cart, manage quantities, and simulate a checkout.

---

## 📁 Folder Structure

```
shopping-cart/
├── backend/
│   ├── server.js           # Express server (API)
│   ├── productsData.js     # Hardcoded product data (no DB)
│   ├── package.json        # Backend dependencies
│   └── images/             # Product images
│
├── frontend/
│   ├── index.html          # Product listing UI
│   ├── style.css           # Styles for layout and responsiveness
│   ├── script.js           # Frontend logic for fetching and managing cart
│
└── README.md               # Project documentation
```

---

## 🚀 How to Run the Project

### 🖥️ Backend

```bash
git clone https://github.com/Srinu-lokam/simple-shopping-cart.git
cd shopping-cart/backend
npm install
npm start
```

Server runs at: **http://localhost:3000**

**Live Deployment:**
- Products API → https://simple-shopping-cart-backend-o3bs.onrender.com/products  
- Checkout API → https://simple-shopping-cart-backend-o3bs.onrender.com/checkout  
- Example Image → https://simple-shopping-cart-backend-o3bs.onrender.com/images/Apple%20iPhone%2014%20Pro%20Max.webp

---

### 🌐 Frontend

Simply open **`frontend/index.html`** in your browser.  
Or serve it using a local static server (like VS Code Live Server).  
The frontend automatically fetches products from the backend.

---

## 📱 Features

### 🧭 Frontend
- Display products in a grid with image, price, and discount.  
- Add products to a shopping cart.  
- Change item quantities or remove items.  
- Cart persists in **localStorage**.  
- Checkout (Place Order) button sends cart data to the backend.

### ⚙️ Backend
- **GET /products** → Returns a hardcoded list of products.  
- **POST /checkout** → Accepts cart data and responds with success message.  
- Serves product images via `/images`.

---

## 🛠️ Tech Stack

- Node.js  
- Express.js  
- Vanilla JavaScript / HTML / CSS

---

## 🔗 API Endpoints

| Method | Endpoint     | Description                     |
|--------|--------------|---------------------------------|
| GET    | /products    | Fetch the list of products      |
| POST   | /checkout    | Send cart data & simulate order |
| GET    | /images/:img | Fetch product image by filename |

---

## 🧠 Design Choices & Assumptions

- No Database → Product data is hardcoded (`productsData.js`)  
- Static Images → Served from backend `/images` folder  
- Local Cart State → Managed in `localStorage` for persistence  
- Minimal Backend → Focus on RESTful design and clean API separation  

---

## 🧪 Test Cases

You can test the `/products` endpoint using **Postman** or **curl**:

```bash
curl http://localhost:3000/products
# or
curl https://simple-shopping-cart-backend-o3bs.onrender.com/products
```

Expected output → JSON array of products ✅

---

## 🌐 Deployment

- **Backend:** [https://simple-shopping-cart-backend-o3bs.onrender.com](https://simple-shopping-cart-backend-o3bs.onrender.com)  
- **Frontend:** Can be hosted on GitHub Pages or Netlify  
  Just ensure `apiUrl` in `script.js` points to your deployed backend or localhost.

---

##  Screenshots
![Homepage screenshot](<./frontend/images/home.png>)
![Cartmodal screenshot](<./frontend/images/cart.png>)

---

## 💡 Notes

- Ensure all product images exist in the backend `/images` folder.  
- `frontend/script.js` uses live backend URLs for fetching products and checkout.  

---

## 🙋‍♂️ Author

**Srinu Lokam**  
GitHub: [@Srinu-lokam](https://github.com/Srinu-lokam)
