# Medicine Expiry Tracker

A full-stack web application to track medicine expiry dates, scan labels with OCR, get expiry reminders, and find safe disposal locations.

## Features

- **User accounts**  Register and login with JWT authentication
- **Medicine cabinet**  Add, edit, and delete medicines with expiry dates, quantity, and notes
- **OCR scan**  Upload or capture an image; Tesseract extracts text and parses expiry dates
- **Dashboard**  Overview of medicines nearing expiry
- **Disposal map**  List of medicine disposal points (name, address, coordinates, hours)
- **Scheduled alerts**  Hangfire job runs daily at 08:00 UTC for medicines expiring within 30 days (email / web push when configured)

## Tech stack

| Layer | Technologies |
|-------|----------------|
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, React Query, Zustand, Axios |
| **Backend** | ASP.NET Core 8, Entity Framework Core, SQL Server |
| **Auth** | JWT Bearer, BCrypt password hashing |
| **Jobs** | Hangfire (SQL Server storage) |
| **OCR** | Tesseract |
| **API docs** | Swagger / OpenAPI |
| **Logging** | Serilog |

## Project structure

```
medicine-expiry-tracker/
├── backend/                 # ASP.NET Core Web API
│   ├── Controllers/
│   ├── Data/
│   ├── DTOs/
│   ├── Migrations/
│   ├── Models/
│   ├── Repositories/
│   ├── Services/
│   └── Swagger/
├── frontend/                # React + Vite SPA
│   └── src/
│       ├── api/
│       ├── components/
│       ├── pages/
│       └── store/
└── MedicineExpiryTracker.sln
```

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org/) 18+ (for the frontend)
- **SQL Server LocalDB** (included with Visual Studio / SQL Server Express)  
  Connection string uses `(localdb)\mssqllocaldb`
- **Tesseract language data** (optional, for OCR)   place `eng.traineddata` in `backend/tessdata/`

## Getting started

### 1. Database

From the `backend` folder:

```powershell
cd backend
dotnet ef database update
```

This creates the database (`MedicineExpiryTracker_Dev` in Development) and applies migrations.

### 2. Backend API

```powershell
cd backend
dotnet run --launch-profile http
```

| Resource | URL |
|----------|-----|
| Swagger UI | http://localhost:7000/swagger |
| Hangfire dashboard | http://localhost:7000/hangfire |
| API base | http://localhost:7000/api |

> **Note:** `http://localhost:7000/` returns **404**   there is no home page. Use `/swagger` for the API UI.

### 3. Frontend

In a **second terminal**:

```powershell
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173/** in your browser.

The Vite dev server proxies `/api` requests to `http://localhost:7000` (see `frontend/vite.config.ts`).

## Configuration

### Backend (`backend/appsettings.json`)

| Section | Purpose |
|---------|---------|
| `ConnectionStrings:DefaultConnection` | SQL Server connection |
| `Jwt` | Secret key, issuer, audience (change `Key` before production) |
| `Tesseract` | `DataPath` (folder with `.traineddata`), `Language` |
| `Smtp` | Email notifications (optional) |
| `WebPush` | Browser push notifications (optional) |

Development overrides live in `backend/appsettings.Development.json`.

### Frontend

API calls use base URL `/api` and rely on the Vite proxy during development. No `.env` file is required for local setup.

## API endpoints

### Auth (public)

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/auth/register` | Create account |
| `POST` | `/api/auth/login` | Login, returns JWT |

### Medicines (JWT required)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/medicines` | List current user's medicines |
| `GET` | `/api/medicines/{id}` | Get one medicine |
| `POST` | `/api/medicines` | Create medicine |
| `PUT` | `/api/medicines/{id}` | Update medicine |
| `DELETE` | `/api/medicines/{id}` | Delete medicine |

### OCR (JWT required)

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/ocr/scan` | `multipart/form-data` with `file`   returns parsed expiry date |

### Disposal points (public)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/disposalpoints` | List disposal locations |

Use **Authorize** in Swagger with: `Bearer <your-jwt-token>`.

## Troubleshooting

### Port 7000 already in use

Another backend instance (or another app) is using the port.

```powershell
netstat -ano | findstr ":7000"
```

Stop the process (replace `6900` with the PID from the `LISTENING` line):

```powershell
Stop-Process -Id 6900 -Force
```

Or free the port in one step:

```powershell
Stop-Process -Id (Get-NetTCPConnection -LocalPort 7000 -State Listen).OwningProcess -Force
```

Then run `dotnet run` again. Only run **one** backend instance at a time.

### Swagger “Failed to load API definition”

Usually fixed in this repo by not using `[FromForm]` on `IFormFile`. If it recurs, open http://localhost:7000/swagger/v1/swagger.json and check the error message.

### OCR not working

Ensure `backend/tessdata/eng.traineddata` exists. Download from the [Tesseract tessdata repository](https://github.com/tesseract-ocr/tessdata).

### Frontend cannot reach API

1. Confirm the backend is running on port **7000**
2. Confirm the frontend is on port **5173** (proxy enabled)
3. Check browser devtools → Network for failed `/api` calls

## Build for production

**Backend:**

```powershell
cd backend
dotnet publish -c Release -o ./publish
```

**Frontend:**

```powershell
cd frontend
npm run build
```

Serve the `frontend/dist` folder with a static host and point API requests to your deployed backend URL (update proxy or `baseURL` as needed).

## License

Private / educational use   add a license file if you plan to distribute this project.
