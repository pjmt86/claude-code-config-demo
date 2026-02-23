Backend:
cd C:\Workspace\ai-eval-demo\backend
C:\Users\theda\AppData\Local\Python\bin\python.exe -m pip install -r requirements.txt
C:\Users\theda\AppData\Local\Python\bin\python.exe -m uvicorn main:app --reload

# → http://localhost:8000/docs

Frontend:
cd C:\Workspace\ai-eval-demo\frontend
copy .env.example .env
npm install
npm run dev

# → http://localhost:5173
