# Hi there, I'm Prasad Shinde 👋

### Data Science | ML Engineer | MLOps Enthusiast | Building End-to-End Machine Learning Systems

I build and deploy production-grade ML systems — from data preprocessing and model training to experiment tracking, model registry, and cloud deployment. I'm particularly interested in **MLOps**, **NLP**, and **emotion detection**, and I enjoy turning research ideas into working applications.

---

## 🔭 What I'm Working On

**End-to-End Text Emotion Detection** — A complete MLOps pipeline that classifies text into six emotions (sadness, joy, love, anger, fear, surprise).

- **Model**: BiGRU with Keras/TensorFlow
- **Tracking & Registry**: MLflow + DagsHub
- **Serving**: FastAPI with lifespan management
- **Frontend**: Static HTML/JS served via FastAPI
- **Deployment**: Docker + Render
- **CI/CD**: GitHub Actions

The inference service loads the **champion model** directly from the MLflow Model Registry using aliases — no hardcoded model paths. When a new model is promoted to champion, the service picks it up automatically.

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| **Languages** | Python, SQL, JavaScript |
| **ML/DL** | TensorFlow, Keras, Scikit-learn, HuggingFace |
| **MLOps** | MLflow, DagsHub, DVC, GitHub Actions |
| **Serving** | FastAPI, Uvicorn, Docker |
| **Cloud** | Render, AWS EC2 |
| **Data** | Pandas, NumPy |

---

## 📌 Featured Projects

### 🎭 End-to-End Text Emotion Detection
Full MLOps pipeline: data → training → MLflow registry → FastAPI serving → Docker → Render deployment.  
🔗 [Repository](https://github.com/prasadshinde-2005/End-to-End-text-emotion-detection)

### 📊 MLflow Experiment Tracking with DagsHub
Remote experiment tracking and model registry using DagsHub as the MLflow backend, with champion/challenger alias management.

### 🚀 FastAPI Model Serving Template
Reusable FastAPI template with lifespan-based model loading, CORS, static file serving, and health checks.

---

## 📈 GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=prasadshinde-2005&show_icons=true&theme=default)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=prasadshinde-2005&layout=compact&theme=default)

---

## 📫 Connect With Me

- **GitHub**: [@prasadshinde-2005](https://github.com/prasadshinde-2005)
- **DagsHub**: [prasadshinde-2005](https://dagshub.com/prasadshinde-2005)
- **Email**: your.email@example.com

---

*Currently learning: LLM fine-tuning, vector databases, and production monitoring for ML systems.*
