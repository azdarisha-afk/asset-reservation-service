# Asset Reservation Service

Backend API untuk mengelola asset dan reservation dengan JWT authentication dan role-based access (admin & member).

## Features

- Register & Login user
- JWT Authentication
- Protected routes (/me)
- Role-based access (admin & member)
- Asset management (admin)
- Reservation system
- Approve / Reject reservation (admin)
- Cancel / Return reservation (member)
- Overlapping date validation

## Tech Stack

- Go
- Gin
- PostgreSQL
- JWT
- bcrypt

## Environment Variables

```
APP_PORT=8080

DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=asset_reservation
DB_SSLMODE=disable

JWT_SECRET=supersecretkey
```

## Run Project

```
go mod tidy
go run ./cmd/api
```

## Main Endpoints

### Auth
- POST /auth/register
- POST /auth/login

### User
- GET /me

### Assets
- GET /assets
- GET /assets/:id
- POST /admin/assets
- PATCH /admin/assets/:id
- DELETE /admin/assets/:id

### Reservations
- POST /reservations
- GET /reservations/me
- PATCH /reservations/:id/cancel
- PATCH /reservations/:id/return
- GET /admin/reservations
- PATCH /admin/reservations/:id/approve
- PATCH /admin/reservations/:id/reject

## Demo Flow

1. Register user
2. Login (admin & member)
3. Admin create asset
4. Member create reservation
5. Admin approve reservation
6. Member check status
7. Test overlap (should fail)
8. Member return asset
9. Create reservation again
