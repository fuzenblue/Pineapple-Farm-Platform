# Pineapple Farm Platform

A web app for a pineapple farm. Customers can book workshops, order products and read articles on the main site. Staff use a separate admin site to add workshops and products, view bookings and update order status.

The repository has three parts:

| Folder | Purpose | Main technologies |
|---|---|---|
| `frontend/` | Customer site | React, Vite, Tailwind CSS, daisyUI |
| `admin/` | Admin site | React, Vite, Tailwind CSS, daisyUI |
| `backend/` | API used by both sites | Express, Mongoose, JWT |

Data is stored in MongoDB. Uploaded images and videos go to Cloudinary.

Card payment is simulated: the order is saved as paid, but no money is charged.

## Requirements

- Node.js 18, or 20 and later (Vite 5 does not support 16 or 19)
- A MongoDB database, either local or on Atlas
- A Cloudinary account, if you want to test image and video uploads

## Installation

```bash
git clone https://github.com/fuzenblue/Pineapple-Farm-Platform.git
cd Pineapple-Farm-Platform
npm install --prefix backend
npm install --prefix frontend
npm install --prefix admin
```

## Configuration

Copy the example file to `.env` in each folder:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
cp admin/.env.example admin/.env
```

Then fill in `backend/.env`:

| Variable | Value |
|---|---|
| `MONGODB_URI` | MongoDB connection string without a database name. The code appends `/pineapple_slice`. |
| `JWT_SECRET` | A long random string |
| `CLOUDINARY_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_SECRET_KEY` | Credentials from your Cloudinary dashboard |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | The login you want to use for the admin site |
| `PORT` | API port, 4000 by default |

The `.env` files in `frontend` and `admin` only contain `VITE_BACKEND_URL`. Leave it as it is unless you change the API port.

Do not commit `.env` files.

## Running the project

Open three terminals and run these in order:

```bash
npm run server --prefix backend
```

```bash
npm run dev --prefix frontend
```

```bash
npm run dev --prefix admin
```

| Part | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Admin | http://localhost:5174 |
| API | http://localhost:4000 |

Start the frontend before the admin site. Both try port 5173 first, and whichever starts second moves to 5174.

Log in to the admin site with the `ADMIN_EMAIL` and `ADMIN_PASSWORD` you set in `backend/.env`.

## Live sites

- Frontend: https://pineapple-slice-frontend.onrender.com
- Admin: https://pineapple-slice-admin.onrender.com
- API: https://pineapple-slice-backend.onrender.com
