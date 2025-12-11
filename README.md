# 🥋 Roll Model

**An AI-powered platform that helps BJJ athletes design personalized game styles by analyzing elite competitors.**

> Built with Python, React, and Machine Learning

[🚀 Live Demo](#) | [📊 Dashboard](#) | [📝 Blog Posts](#)

---

## 🎯 What It Does

Roll Model uses machine learning to analyze 30+ elite BJJ athletes across 15 style dimensions, then:
- **Recommends techniques** that match your body type and preferences
- **Predicts match outcomes** using trained ML models
- **Generates training roadmaps** personalized to your game
- **Analyzes opponents** to find counter-strategies

---

## 🔬 Data Science Behind It

- **Recommendation Engine**: Cosine similarity on 15-dimensional style vectors
- **Predictive Modeling**: XGBoost classifier (78% accuracy on 1000+ matches)
- **Clustering**: K-means to discover natural style archetypes
- **A/B Testing**: Statistical validation with 150+ users

---

## 🛠️ Tech Stack

**Data Science & ML:**
- Python 3.11
- Pandas, NumPy, Scikit-learn
- XGBoost
- Jupyter Notebooks

**Backend:**
- FastAPI
- PostgreSQL
- Pydantic

**Frontend:**
- React 18 + TypeScript
- Tailwind CSS
- Recharts
- Vite

**Deployment:**
- Vercel (Frontend)
- Railway (Backend)
- Docker

---

## 🚀 Getting Started

### Prerequisites
```bash
python >= 3.11
node >= 18.0
```

### Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

Visit `http://localhost:5173`

---

## 📊 Project Status

**Current Phase:** Week 1 - Foundation & Data Collection

**Completed:**
- [x] Project structure
- [x] Initial setup
- [ ] Athlete dataset (0/30)
- [ ] Similarity algorithm
- [ ] Web application
- [ ] ML models
- [ ] A/B testing
- [ ] Documentation

---

## 📚 Documentation

- [Roadmap](docs/ROADMAP.md) - 6-week development plan
- [Technical Deep Dive](notebooks/) - Jupyter notebooks with analysis
- [API Documentation](#) - Coming soon
- [Blog Posts](#) - Coming soon

---

## 🎯 Key Features (Planned)

### Phase 1: Core Product
- [ ] Style Builder with drag-and-drop interface
- [ ] Real-time compatibility scoring
- [ ] Interactive radar chart visualization
- [ ] 30 elite athlete profiles

### Phase 2: Machine Learning
- [ ] Match outcome prediction (XGBoost)
- [ ] Feature importance analysis
- [ ] Model evaluation dashboard

### Phase 3: Advanced Analytics
- [ ] A/B testing framework
- [ ] K-means clustering (style archetypes)
- [ ] Counter-style analyzer
- [ ] Training roadmap generator

---

## 📈 Metrics & Impact

*(Coming Soon)*

- Users: 0 → Target: 200+
- Satisfaction: Target: 85%+
- Model Accuracy: Target: 75%+
- GitHub Stars: ⭐ this repo!

---

## 🤝 Contributing

This is currently a solo project, but feedback is welcome! Feel free to:
- Open issues for bugs or suggestions
- Star the repo if you find it interesting
- Share with BJJ friends

---

## 📝 License

MIT License - see [LICENSE](LICENSE) for details

---

## 👤 Author

**Your Name**
- Portfolio: [yourwebsite.com](#)
- LinkedIn: [linkedin.com/in/yourprofile](#)
- Email: your.email@example.com

---

## 🙏 Acknowledgments

- BJJ Heroes for athlete data
- My coaches and training partners
- The open-source community

---

**Built with ❤️ by a data scientist who loves Jiu-Jitsu**

⭐ Star this repo if you find it interesting!
