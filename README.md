# Local Run

1. Install backend dependencies if they are not already installed.

```powershell
python -m pip install -r backend\requirements.txt
```

2. Install frontend dependencies if they are not already installed.

```powershell
cd frontend
npm install
cd ..
```

3. Start the backend.

```powershell
cd backend
python -m uvicorn app.main:app --reload
```

4. In a second terminal, start the frontend.

```powershell
cd frontend
npm run dev
```

5. Open `http://localhost:5173` in the browser.



terminal1

step1->  cd '.\AI DRIVEN ROAD EXPANSION RECOMMENDATION SYSTEM BASED ON VEHICLE TRAFFIC PATTERNS\AI DRIVEN ROAD EXPANSION RECOMMENDATION SYSTEM BASED ON VEHICLE TRAFFIC PATTERNS\backend'

step2-> py -3.11 -m uvicorn app.main:app --reload



terminal2

step1->  cd '.\AI DRIVEN ROAD EXPANSION RECOMMENDATION SYSTEM BASED ON VEHICLE TRAFFIC PATTERNS\AI DRIVEN ROAD EXPANSION RECOMMENDATION SYSTEM BASED ON VEHICLE TRAFFIC PATTERNS\frontend'

step2-> npm run dev



terminal 3:(optional for deleting previous running frames)
step 1:curl http://127.0.0.1:8000/api/runs
step 2 :Invoke-WebRequest -Uri "http://127.0.0.1:8000/api/runs/<run id>/cancel" -Method POST



 Open `http://localhost:5173` in the browser.



swagger: http://127.0.0.1:8000/docs