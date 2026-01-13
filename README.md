# RecoverX - Data Recovery Service Platform

![RecoverX Banner](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200&h=400&fit=crop&q=80)

## 🚀 Overview

RecoverX is a complete, production-ready data recovery service platform for **Telangana & Andhra Pradesh** featuring:

- **Modern Frontend**: Responsive single-page application with TailwindCSS
- **Modular Structure**: Easy-to-customize separated CSS, JS, and data files
- **Admin Dashboard**: Full CRUD operations for services, testimonials, and inquiries
- **Simulated Backend**: API-ready architecture for easy backend integration
- **Professional Design**: Blue/white/gray palette with Roboto/Open Sans fonts

## 📁 Project Structure (Modular)

```
recoverx/
├── index.html          # Main HTML file (sections clearly marked)
├── css/
│   └── styles.css      # All custom CSS styles & animations
├── js/
│   ├── data.js         # ⭐ CUSTOMIZE: Services, testimonials, company info
│   ├── icons.js        # SVG icons library
│   └── app.js          # Main application logic
└── README.md           # Documentation
```

### 🎯 Easy Customization Guide

| To Change... | Edit This File |
|--------------|----------------|
| Services (add/remove/modify) | `js/data.js` → `SERVICES_DATA` |
| Testimonials | `js/data.js` → `TESTIMONIALS_DATA` |
| Company info (phone, email, address) | `js/data.js` → `COMPANY_INFO` |
| Why Choose Us features | `js/data.js` → `FEATURES_DATA` |
| Hero stats | `js/data.js` → `HERO_STATS` |
| Admin credentials | `js/data.js` → `ADMIN_CREDENTIALS` |
| Colors & animations | `css/styles.css` |
| Icons | `js/icons.js` |
| HTML sections | `index.html` (clearly commented) |

## 📋 Features

### Public Website
- ✅ Hero section with tech-themed visuals
- ✅ Services grid with "Coming Soon" tags (Hard Drive, RAID, Cloud, Phone)
- ✅ Testimonials carousel (local customers from Telangana & AP)
- ✅ Contact form with validation
- ✅ Responsive navigation with mobile menu
- ✅ Professional footer with social links

### Admin Dashboard
- ✅ JWT-simulated authentication
- ✅ Customer inquiry management
- ✅ Services CRUD operations
- ✅ Testimonials management
- ✅ Statistics dashboard

## 🛠️ Quick Start

1. Open `index.html` in any browser
2. To customize, edit files in `js/data.js`
3. Test admin: Click "Admin" → Login with demo credentials

### Demo Credentials
- **Email**: admin@recoverx.com
- **Password**: admin123

---

## 📁 Full-Stack Project Structure

To expand this into a complete full-stack application, use the following structure:

```
recoverx/
├── frontend/                 # Next.js + TypeScript Frontend
│   ├── src/
│   │   ├── app/
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx
│   │   │   └── admin/
│   │   │       └── page.tsx
│   │   ├── components/
│   │   │   ├── Navbar.tsx
│   │   │   ├── Hero.tsx
│   │   │   ├── Services.tsx
│   │   │   ├── Testimonials.tsx
│   │   │   ├── Contact.tsx
│   │   │   └── Footer.tsx
│   │   ├── lib/
│   │   │   └── api.ts
│   │   └── types/
│   │       └── index.ts
│   ├── package.json
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   └── Dockerfile
│
├── backend/                  # Node.js/Express or FastAPI Backend
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── contactController.js
│   │   │   ├── servicesController.js
│   │   │   └── testimonialsController.js
│   │   ├── models/
│   │   │   ├── Customer.js
│   │   │   ├── Service.js
│   │   │   └── Testimonial.js
│   │   ├── routes/
│   │   │   └── api.js
│   │   ├── middleware/
│   │   │   └── auth.js
│   │   └── index.js
│   ├── package.json
│   └── Dockerfile
│
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 🔧 Backend API Specification

### Authentication

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "admin@recoverx.com",
  "password": "admin123"
}

Response:
{
  "token": "jwt_token_here",
  "user": { "email": "admin@recoverx.com", "role": "admin" }
}
```

### Services

```http
GET /api/services
Authorization: Bearer <token> (optional)

Response:
[
  {
    "id": 1,
    "name": "Hard Drive Recovery",
    "description": "...",
    "icon": "hard-drive",
    "image": "https://..."
  }
]

POST /api/services
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "SSD Recovery",
  "description": "...",
  "icon": "ssd"
}

DELETE /api/services/:id
Authorization: Bearer <token>
```

### Testimonials

```http
GET /api/testimonials

Response:
[
  {
    "id": 1,
    "name": "Sarah Johnson",
    "role": "CEO, TechStart Inc.",
    "content": "...",
    "rating": 5,
    "image": "https://..."
  }
]

POST /api/testimonials
Authorization: Bearer <token>

DELETE /api/testimonials/:id
Authorization: Bearer <token>
```

### Contact/Inquiries

```http
POST /api/contact
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+1234567890",
  "service": "hard-drive",
  "message": "I need help..."
}

GET /api/inquiries
Authorization: Bearer <token>

DELETE /api/inquiries/:id
Authorization: Bearer <token>
```

---

## 🗄️ Database Schema

### PostgreSQL/MySQL Schema

```sql
-- Customers/Inquiries Table
CREATE TABLE inquiries (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(50),
    service VARCHAR(100),
    message TEXT NOT NULL,
    status VARCHAR(50) DEFAULT 'new',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Services Table
CREATE TABLE services (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    icon VARCHAR(100),
    image VARCHAR(500),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Testimonials Table
CREATE TABLE testimonials (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    role VARCHAR(255),
    content TEXT NOT NULL,
    rating INTEGER CHECK (rating >= 1 AND rating <= 5),
    image VARCHAR(500),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Admin Users Table
CREATE TABLE admin_users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(50) DEFAULT 'admin',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Seed Data

```sql
-- Seed Services
INSERT INTO services (name, description, icon, image) VALUES
('Hard Drive Recovery', 'Recover data from damaged, failed, or corrupted hard drives with 98% success rate.', 'hard-drive', 'https://images.unsplash.com/photo-1597852074816-d933c7d2b988?w=400'),
('RAID Recovery', 'Expert RAID array recovery for all configurations including RAID 0, 1, 5, 6, and 10.', 'raid', 'https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=400'),
('Cloud Recovery', 'Recover lost data from cloud storage platforms including AWS, Azure, Google Cloud.', 'cloud', 'https://images.unsplash.com/photo-1544197150-b99a580bb7a8?w=400'),
('Phone Recovery', 'Retrieve data from damaged or broken smartphones. Support for iOS and Android.', 'phone', 'https://images.unsplash.com/photo-1512054502232-10a0a035d672?w=400');

-- Seed Testimonials
INSERT INTO testimonials (name, role, content, rating, image) VALUES
('Sarah Johnson', 'CEO, TechStart Inc.', 'RecoverX saved our company! Their team recovered 100% of our data in just 48 hours.', 5, 'https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=150'),
('Michael Chen', 'IT Director, GlobalCorp', 'We have used RecoverX for multiple RAID recoveries. Their expertise is unmatched.', 5, 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=150');
```

---

## 🐳 Docker Configuration

### docker-compose.yml

```yaml
version: '3.8'

services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://backend:8000/api
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/recoverx
      - JWT_SECRET=${JWT_SECRET}
      - NODE_ENV=production
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=recoverx
    ports:
      - "5432:5432"

volumes:
  postgres_data:
```

### Backend Dockerfile (Node.js)

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 8000

CMD ["node", "src/index.js"]
```

### Frontend Dockerfile (Next.js)

```dockerfile
FROM node:18-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:18-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production

COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/node_modules ./node_modules

EXPOSE 3000

CMD ["npm", "start"]
```

---

## 🔐 Environment Variables

Create a `.env` file:

```env
# Database
DATABASE_URL=postgresql://postgres:password@localhost:5432/recoverx

# JWT
JWT_SECRET=your-super-secret-jwt-key-change-in-production

# Email Service (optional)
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your-email@example.com
SMTP_PASS=your-email-password

# Frontend
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

---

## 🚀 Deployment

### Vercel (Frontend)

1. Push your frontend to GitHub
2. Connect to Vercel
3. Set environment variables
4. Deploy!

### Fly.io (Backend)

```bash
cd backend
flyctl launch
flyctl secrets set JWT_SECRET=your-secret
flyctl secrets set DATABASE_URL=your-db-url
flyctl deploy
```

### Heroku (Backend)

```bash
cd backend
heroku create recoverx-api
heroku addons:create heroku-postgresql:hobby-dev
heroku config:set JWT_SECRET=your-secret
git push heroku main
```

---

## 📱 Quick Start (Current Demo)

1. Open `index.html` in any browser
2. Explore the public website
3. Click "Admin" to access the dashboard
4. Use demo credentials: `admin@recoverx.com` / `admin123`
5. Test all features including contact form submission

---

## 🎨 Customization

### Colors (TailwindCSS)

```css
/* Primary Blue */
--primary: #1E40AF;
--secondary: #3B82F6;
--light-blue: #DBEAFE;

/* Neutrals */
--dark-gray: #1F2937;
--medium-gray: #6B7280;
--light-gray: #F3F4F6;
```

### Fonts

- **Headings**: Roboto (700, 900)
- **Body**: Open Sans (400, 500, 600)

### Images

Replace placeholder images with your own:
- Hero: `1920x1080` tech-themed background
- Services: `800x600` per service
- Testimonials: `200x200` profile photos

---

## 📄 License

MIT License - Feel free to use for commercial projects.

---

## 🤝 Support

For questions or customization requests:
- Email: support@recoverx.com
- Website: https://recoverx.com

---

Built with ❤️ for data recovery professionals
