# Intelligent_Market_Research_Assistant
Intelligent Market Research Assistant
Powered by IBM Granite-4 (watsonx.ai)
A full-stack AI-powered market research platform that synthesizes market data, competitor intelligence, trend forecasts, and sentiment analysis using IBM's Granite-4 model.

Features
Module	Description
💬 AI Research Chat	Conversational market research with 5 specialized modes
⚡ Quick Insights	Rapid 5-point market insights on any topic
🏢 Competitor Analysis	Deep SWOT + strategic recommendations
📈 Trend Forecaster	Emerging trends by industry & region
💡 Sentiment Analyzer	Customer feedback & brand perception analysis
📄 Report Generator	Executive-ready full market research reports
🗂️ Dashboard	Session stats, activity log, workflow shortcuts
Setup & Run
1. Install dependencies
pip install -r requirements.txt
2. Start the backend
python app.py
3. Open the app
Navigate to: http://localhost:5000

IBM watsonx Configuration
The following credentials are pre-configured in app.py:

Key	Value
API Endpoint	https://eu-de.ml.cloud.ibm.com/ml/v1/text/chat?version=2023-05-29
Model	ibm/granite-4-h-small
Project ID	90c777b2-09cc-43bc-8a85-9c0c6292786a
Architecture
index.html          ← Single-page dashboard UI (pure HTML/CSS/JS)
app.py              ← Flask backend + IBM watsonx API integration
requirements.txt    ← Python dependencies
API Endpoints
Endpoint	Method	Description
GET /	GET	Serves the dashboard UI
/api/chat	POST	General research chat (5 modes)
/api/quick-insights	POST	Rapid bullet-point insights
/api/analyze/competitor	POST	Competitor intelligence
/api/analyze/trends	POST	Market trend forecast
/api/analyze/sentiment	POST	Consumer sentiment analysis
/api/report/generate	POST	Full market research report
