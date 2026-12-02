# 🛒 ShopSphere

A full-stack ecommerce web application with a Django REST API backend and a React (Vite) frontend.

**🔗 Live Demo:** https://shopsphere-beryl-three.vercel.app
**⚙️ Backend API:** https://shopsphere-xrcx.onrender.com/api/products/

> Note: The backend runs on Render's free plan, so the first load may take up to 50 seconds while the server wakes up.

## Features
- Browse products (electronics, groceries and more)
- Search products by name or description
- Filter by category
- Sort by price (low to high / high to low)
- Featured products section
- Product details page
- Admin-only product management (create, update, delete)
- Responsive design

## Tech Stack
**Frontend:** React, Vite, JavaScript, CSS
**Backend:** Python, Django, Django REST Framework
**Deployment:** Vercel (frontend), Render (backend)
**Tools:** Git, GitHub, VS Code

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products/` | List all products |
| GET | `/api/products/?search=shoe` | Search by name/description |
| GET | `/api/products/?category=shoes` | Filter by category slug |
| GET | `/api/products/?ordering=price` | Sort by price (`-price` for high to low) |
| GET | `/api/products/?featured=true` | Featured products only |
| GET | `/api/products/5/` | Product details |
| POST/PUT/PATCH/DELETE | `/api/products/` | Admin only |

## Screenshots
Add 2–3 screenshots here:
```


![Home Page](screenshots/home.png)


```

## Run Locally

### Backend
```bash
cd backend
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

Create a `.env` file in the frontend folder:
```
VITE_API_URL=http://127.0.0.1:8000
```

## Author
**Anushka Nellipalli**
B.Tech ECE, JNTUA College of Engineering, Kalikiri
GitHub: [AnushkaNellipalli](https://github.com/AnushkaNellipalli)
#  ecommerce
