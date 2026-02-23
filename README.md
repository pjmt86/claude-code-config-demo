Backend:
cd C:\Workspace\ai-eval-demo\backend
pip install -r requirements.txt
uvicorn main:app --reload

# → http://localhost:8000/docs

Frontend:
cd C:\Workspace\ai-eval-demo\frontend
copy .env.example .env
npm install
npm run dev

# → http://localhost:5173
