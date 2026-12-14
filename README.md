# Laundry Shop

Monorepo for the Laundry Shop project, combining the backend and frontend in one repository.

| Folder | Description | Original repo |
| --- | --- | --- |
| [`backend/`](backend) | Backend API (NestJS, MongoDB, Socket.IO) | [Laundry_Shop_Backend](https://github.com/Thanathorn1/Laundry_Shop_Backend) |
| [`frontend/`](frontend) | Frontend web app (Next.js 16, React 19, Tailwind CSS, Leaflet) | [Laundry_Shop_Frontend](https://github.com/Thanathorn1/Laundry_Shop_Frontend) |

The commit history of both original repositories is preserved.

## Getting started

```bash
# Backend
cd backend
cp .env.example .env   # then fill in the values
npm install
npm run start:dev

# Frontend (in another terminal)
cd frontend
echo NEXT_PUBLIC_API_URL=http://localhost:3000 > .env.local
npm install
npm run dev -- -p 3001
```

The backend runs on port 3000 by default and allows CORS from `FRONTEND_URL` (default `http://localhost:3001`), so run the frontend on port 3001.

See [`backend/README.md`](backend/README.md) and [`frontend/README.md`](frontend/README.md) for details.
