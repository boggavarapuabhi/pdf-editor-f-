# PDF Text Editor GPT (Docker Version)

## 🚀 Deploy to Render (easiest way)
1. Create a new **GitHub repository** and upload all these files.
2. On [Render](https://render.com) → New → **Web Service**
3. Connect your GitHub repo.
4. When Render asks, select **Environment: Docker**.
5. Leave Build/Start Commands blank (Render will use Dockerfile automatically).
6. Wait for **Deploy succeeded**.
7. Visit: `https://<your-app>.onrender.com/healthz` → should return `{"status":"ok"}`.

## 🧠 Connect to Custom GPT
1. In ChatGPT → Create a GPT → Actions → Import from file → upload `openapi.yaml`.
2. Set the **Server URL** to your Render URL (e.g. `https://pdf-editor.onrender.com`).
3. Save → Test → Publish.

## 🧪 Test Locally (optional)
```bash
docker build -t pdf-editor .
docker run -p 8000:8000 pdf-editor
curl http://localhost:8000/healthz
```

## ✅ Key Endpoints
- `/upload` → Upload PDF
- `/edit_replace` → Replace text
- `/download` → Get edited file
