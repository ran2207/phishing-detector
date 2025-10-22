# 🛡️ Phishing Detector

A machine learning system that detects phishing **emails** and **URLs** using NLP and classification models.  
Perfect for showcasing AI + cybersecurity capabilities.

---

## 🚀 Features
- 📨 Email content classification (phishing/safe)
- - 🔗 URL feature extraction and prediction
  - - 🧠 Fine-tuned BERT or XGBoost model
    - - 🧩 REST API for integration
      - - 💻 Streamlit demo UI for quick testing
       
        - ---

        ## 🏗️ Tech Stack
        - **Python:** scikit-learn, LightGBM, Transformers
        - - **API:** FastAPI
          - - **UI:** Streamlit or Next.js
            - - **Deployment:** Render (API) + Streamlit Cloud (UI)
             
              - ---

              ## 📦 Folder Structure

              ```
              notebooks/   → data exploration
              src/         → training and inference code
              api/         → FastAPI
              ui/          → Streamlit web app
              ops/         → Docker, CI/CD
              ```

              ---

              ## ⚙️ Setup
              ```bash
              git clone https://github.com/ran2207/phishing-detector
              cd phishing-detector
              docker-compose up --build
              ```

              ---

              ## 🧠 Roadmap
              - Add URL scraping and features
              - - Add visualization dashboard
                - - Deploy on Streamlit Cloud
                  - - Add REST API authentication
