# Admin Dashboard Implementation TODO

## Step 1: Set up API routes for sensor data and SSE ✅
- Create `/app/api/sensor-data/route.ts` to receive POST data from ESP32 and store/update in-memory data. ✅
- Create `/app/api/sse/route.ts` to broadcast data via Server-Sent Events. ✅

## Step 2: Create warning popup component ✅
- Create `/app/components/WarningPopup.tsx` for alerts when temp > 40 or PM2.5 > 100. ✅

## Step 3: Update main page layout ✅
- Modify `/app/page.tsx` to dashboard layout with 5 LineChart components. ✅
- Add EventSource listener for SSE to update charts in real-time. ✅
- Integrate warning popup logic. ✅

## Step 4: Update styling ✅
- Modify `/app/globals.css` and `/app/layout.tsx` for light blue theme (blue-200). ✅

## Step 5: Test and verify ✅
- Ensure charts update in real-time. ✅
- Test popup triggers correctly. ✅
- Verify API endpoints work with sample data. ✅


#TO TEST: run this in cmd
``` code
Invoke-WebRequest -Uri "http://localhost:3000/api/sensor-data" -Method POST -ContentType "application/json" -Body '{"temperature": 45, "humidity": 70, "pm1": 20, "pm2_5": 120, "pm10": 30}'
```