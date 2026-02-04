# Local Deployment Guide - Healthcare Access Platform

## Prerequisites

1. **Node.js** (v18 or higher)
2. **PostgreSQL** (local server running)
3. **VS Code** (or any code editor)

## Step 1: Download the Project

1. Click the three dots (...) in the top right of the v0 Block view
2. Select "Download ZIP"
3. Extract the ZIP file to your desired location

## Step 2: Install Dependencies

Open terminal in the project folder and run:

```bash
npm install
```

This will install all required packages including:
- `pg` - PostgreSQL client for Node.js
- `bcryptjs` - Password hashing
- Other Next.js dependencies

## Step 3: Configure Database Connection

1. Create a `.env.local` file in the project root:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/healthcare_db
```

Replace:
- `username` - Your PostgreSQL username
- `password` - Your PostgreSQL password  
- `localhost:5432` - Your PostgreSQL host and port
- `healthcare_db` - Your database name

## Step 4: Create Database Tables

Connect to your PostgreSQL database and run the SQL from `scripts/setup-db.sql`:

```sql
-- Run in pgAdmin or psql terminal
\i /path/to/project/scripts/setup-db.sql
```

Or manually execute the SQL:

```sql
-- Area Details Table (from your Excel data)
CREATE TABLE IF NOT EXISTS area_details (
    area_id VARCHAR(10) PRIMARY KEY,
    state VARCHAR(100),
    district VARCHAR(100),
    taluk VARCHAR(100),
    area_name VARCHAR(100),
    area_type VARCHAR(50),
    population INTEGER,
    latitude DECIMAL(10, 6),
    longitude DECIMAL(10, 6)
);

-- Healthcare Facilities Table
CREATE TABLE IF NOT EXISTS healthcare_facilities (
    facility_id VARCHAR(20) PRIMARY KEY,
    facility_name VARCHAR(200) NOT NULL,
    facility_type VARCHAR(50),
    area_id VARCHAR(10) REFERENCES area_details(area_id),
    address TEXT,
    phone_number VARCHAR(20),
    email VARCHAR(100),
    latitude DECIMAL(10, 6),
    longitude DECIMAL(10, 6),
    operating_hours VARCHAR(100),
    emergency_services BOOLEAN DEFAULT false,
    specializations TEXT[]
);

-- Hospital Accounts Table
CREATE TABLE IF NOT EXISTS hospital_accounts (
    account_id VARCHAR(20) PRIMARY KEY,
    facility_id VARCHAR(20) REFERENCES healthcare_facilities(facility_id),
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Doctors Table
CREATE TABLE IF NOT EXISTS doctors (
    doctor_id VARCHAR(20) PRIMARY KEY,
    facility_id VARCHAR(20) REFERENCES healthcare_facilities(facility_id),
    doctor_name VARCHAR(100) NOT NULL,
    specialization VARCHAR(100),
    qualification VARCHAR(200),
    experience_years INTEGER DEFAULT 0,
    consultation_fee DECIMAL(10, 2),
    available_slots INTEGER DEFAULT 10,
    rating DECIMAL(2, 1) DEFAULT 5.0,
    reviews_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Appointments Table
CREATE TABLE IF NOT EXISTS appointments (
    appointment_id VARCHAR(20) PRIMARY KEY,
    doctor_id VARCHAR(20) REFERENCES doctors(doctor_id),
    facility_id VARCHAR(20) REFERENCES healthcare_facilities(facility_id),
    patient_name VARCHAR(100) NOT NULL,
    patient_phone VARCHAR(20) NOT NULL,
    patient_email VARCHAR(100),
    appointment_date DATE NOT NULL,
    appointment_time VARCHAR(20) NOT NULL,
    status VARCHAR(20) DEFAULT 'pending',
    reason TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert Area Data from Excel
INSERT INTO area_details VALUES
('HS01', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Hosur Town', 'Semi-Urban', 345000, 12.7409, 77.8253),
('HS02', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Bagalur', 'Rural', 18500, 12.7784, 77.8501),
('HS03', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Kelamangalam', 'Rural', 32000, 12.6042, 77.7903),
('HS04', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Berigai', 'Rural', 27000, 12.6698, 77.8645),
('HS05', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Shoolagiri', 'Semi-Urban', 46000, 12.664, 77.8256),
('HS06', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Denkanikottai', 'Semi-Urban', 52000, 12.5316, 77.7885),
('HS07', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Thally', 'Rural', 24000, 12.5854, 77.6821),
('HS08', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Anchetty', 'Rural', 21000, 12.4413, 77.7839),
('HS09', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Sanamavu', 'Rural', 16500, 12.7132, 77.7458),
('HS10', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Mathigiri', 'Semi-Urban', 38000, 12.6951, 77.8356),
('HS11', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Zuzuvadi', 'Semi-Urban', 29000, 12.7302, 77.7991),
('HS12', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Uddanapalli', 'Rural', 14000, 12.7489, 77.9123),
('HS13', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Chandrapuram', 'Rural', 12500, 12.7067, 77.8834),
('HS14', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Mookandapalli', 'Semi-Urban', 41000, 12.7511, 77.8462),
('HS15', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Kothagondapalli', 'Rural', 9800, 12.7725, 77.8729),
('HS16', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Nallur', 'Rural', 15600, 12.6843, 77.7426),
('HS17', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Thorapalli', 'Rural', 13400, 12.7194, 77.7812),
('HS18', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Chennathur', 'Rural', 11800, 12.6561, 77.7018),
('HS19', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Pannapalli', 'Rural', 10200, 12.6237, 77.7589),
('HS20', 'Tamil Nadu', 'Krishnagiri', 'Hosur', 'Sipcot Phase', 'Semi-Urban', 58000, 12.7684, 77.8219)
ON CONFLICT (area_id) DO NOTHING;
```

## Step 5: Run the Application

```bash
npm run dev
```

The application will start at `http://localhost:3000`

## Features

### For Patients:
- **Home Page** - Overview of healthcare services
- **Emergency Button** - Quick access to emergency services (top of page)
- **SOS Button** - Floating button for immediate help with auto-location detection
- **Hospitals** - Browse all hospitals, filter by area
- **Doctors** - View doctors added by hospitals, book appointments

### For Hospitals:
- **Register** - Create hospital account at `/hospital-register`
- **Login** - Access dashboard at `/hospital-login`
- **Dashboard** - Manage doctors and appointments at `/hospital-dashboard`
  - Add/remove doctors
  - View/manage patient appointments
  - Confirm or cancel bookings

## Location Detection

The app uses **IP-based geolocation** which works without browser location permissions:
- Automatically detects your approximate location from IP address
- Uses multiple fallback services (ip-api.com, ipinfo.io, ipwhois.app)
- Falls back to Hosur coordinates if detection fails

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/location` | GET | Get user location from IP |
| `/api/hospitals` | GET | List all hospitals |
| `/api/hospitals/nearby` | GET | Find nearby hospitals |
| `/api/doctors` | GET | List doctors from database |
| `/api/appointments` | POST | Book new appointment |
| `/api/hospital/login` | POST | Hospital login |
| `/api/hospital/register` | POST | Register hospital |
| `/api/hospital/doctors` | GET/POST/DELETE | Manage doctors |
| `/api/hospital/appointments` | GET/PUT/DELETE | Manage appointments |

## Troubleshooting

### Database Connection Error
- Ensure PostgreSQL service is running
- Verify DATABASE_URL in `.env.local` is correct
- Check if database exists and tables are created

### Location Not Working
- IP-based location works automatically
- If blocked, app uses default Hosur coordinates
- Check browser console for any errors

### Port Already in Use
```bash
npx kill-port 3000
npm run dev
```
