import os
import json
import requests
from flask import Flask, request, jsonify, send_from_directory
from flask_cors import CORS
from datetime import datetime

app = Flask(__name__, static_folder="static")
CORS(app)

# ── IBM watsonx credentials ──────────────────────────────────────────────────
IBM_API_KEY   = "eys7_ZBMltxg3g6BV1QJs1LlQjrl0EdqQq6Qrkl06oqu"
PROJECT_ID    = "90c777b2-09cc-43bc-8a85-9c0c6292786a"
MODEL_ID      = "ibm/granite-4-h-small"
CHAT_URL      = "https://eu-de.ml.cloud.ibm.com/ml/v1/text/chat?version=2023-05-29"
IAM_URL       = "https://iam.cloud.ibm.com/identity/token"

_iam_token_cache = {"token": None, "expires_at": 0}


def get_iam_token() -> str:
    """Fetch (or return cached) IAM bearer token."""
    now = datetime.utcnow().timestamp()
    if _iam_token_cache["token"] and now < _iam_token_cache["expires_at"] - 60:
        return _iam_token_cache["token"]

    resp = requests.post(
        IAM_URL,
        headers={"Content-Type": "application/x-www-form-urlencoded"},
        data={
            "grant_type": "urn:ibm:params:oauth:grant-type:apikey",
            "apikey": IBM_API_KEY,
        },
        timeout=30,
    )
    resp.raise_for_status()
    data = resp.json()
    _iam_token_cache["token"] = data["access_token"]
    _iam_token_cache["expires_at"] = now + data.get("expires_in", 3600)
    return _iam_token_cache["token"]


def call_granite(messages: list, system_prompt: str = "") -> str:
    """Send a conversation to IBM Granite-4 and return the assistant reply."""
    token = get_iam_token()

    payload = {
        "model_id": MODEL_ID,
        "project_id": PROJECT_ID,
        "messages": messages,
        "parameters": {
            "max_new_tokens": 1024,
            "temperature": 0.7,
            "top_p": 0.9,
        },
    }
    if system_prompt:
        payload["messages"] = [{"role": "system", "content": system_prompt}] + messages

    headers = {
        "Authorization": f"Bearer {token}",
        "Content-Type": "application/json",
        "Accept": "application/json",
    }

    resp = requests.post(CHAT_URL, headers=headers, json=payload, timeout=60)
    resp.raise_for_status()
    data = resp.json()
    return data["choices"][0]["message"]["content"]


# ── System prompts per research mode ─────────────────────────────────────────
SYSTEM_PROMPTS = {
    "general": """You are an elite Market Research Analyst AI. Your role is to synthesize 
market data, identify trends, assess competitive landscapes, and deliver precise, 
actionable business intelligence. Always structure your responses with clear sections, 
bullet points where appropriate, and end with 2-3 concrete action recommendations.""",

    "competitor": """You are a Competitive Intelligence Specialist. Analyze competitor 
strategies, market positioning, strengths, weaknesses, and differentiation opportunities. 
Provide SWOT-style insights and strategic recommendations. Be specific, data-driven, 
and identify exploitable market gaps.""",

    "trend": """You are a Market Trend Forecaster. Identify emerging trends, 
technology shifts, consumer behavior changes, and macro-economic signals. 
Classify trends by: timeframe (short/medium/long-term), impact (high/medium/low), 
and confidence level. Always provide leading indicators to watch.""",

    "sentiment": """You are a Consumer Sentiment Analyst. Analyze customer feedback, 
reviews, social signals, and brand perception. Identify pain points, delight factors, 
Net Promoter Score drivers, and unmet needs. Structure output as: Positive signals, 
Negative signals, Key themes, and Recommended responses.""",

    "report": """You are a Strategic Market Research Report Writer. Generate 
comprehensive, executive-ready market research reports. Include: Executive Summary, 
Market Overview, Key Findings, Competitive Landscape, Opportunities & Risks, 
and Strategic Recommendations. Use professional business language.""",
}


# ── REST endpoints ────────────────────────────────────────────────────────────

@app.route("/")
def index():
    return send_from_directory(".", "index.html")


@app.route("/api/chat", methods=["POST"])
def chat():
    """General market research chat endpoint."""
    body = request.get_json(force=True)
    messages  = body.get("messages", [])
    mode      = body.get("mode", "general")
    system_p  = SYSTEM_PROMPTS.get(mode, SYSTEM_PROMPTS["general"])

    try:
        reply = call_granite(messages, system_p)
        return jsonify({"reply": reply, "mode": mode})
    except Exception as exc:
        return jsonify({"error": str(exc)}), 500


@app.route("/api/analyze/competitor", methods=["POST"])
def analyze_competitor():
    """Deep-dive competitor analysis."""
    body    = request.get_json(force=True)
    company = body.get("company", "")
    context = body.get("context", "")

    prompt = f"""Perform a comprehensive competitive analysis for: {company}
Additional context: {context}

Cover: Market positioning, key products/services, pricing strategy, target segments,
recent moves, SWOT analysis, and 3 actionable competitive advantages to exploit."""

    messages = [{"role": "user", "content": prompt}]
    try:
        reply = call_granite(messages, SYSTEM_PROMPTS["competitor"])
        return jsonify({"analysis": reply, "company": company})
    except Exception as exc:
        return jsonify({"error": str(exc)}), 500


@app.route("/api/analyze/trends", methods=["POST"])
def analyze_trends():
    """Market trend forecasting."""
    body     = request.get_json(force=True)
    industry = body.get("industry", "")
    region   = body.get("region", "Global")

    prompt = f"""Analyze current and emerging market trends for the {industry} industry in {region}.

Identify: Top 5 macro trends, disruptive technologies, consumer behavior shifts,
regulatory changes, and market growth opportunities. Classify each by impact and timeframe."""

    messages = [{"role": "user", "content": prompt}]
    try:
        reply = call_granite(messages, SYSTEM_PROMPTS["trend"])
        return jsonify({"trends": reply, "industry": industry, "region": region})
    except Exception as exc:
        return jsonify({"error": str(exc)}), 500


@app.route("/api/analyze/sentiment", methods=["POST"])
def analyze_sentiment():
    """Consumer sentiment analysis."""
    body     = request.get_json(force=True)
    feedback = body.get("feedback", "")
    brand    = body.get("brand", "")

    prompt = f"""Analyze the following customer feedback/reviews for {brand}:

{feedback}

Provide: Overall sentiment score (1-10), top positive themes, top negative themes,
key pain points, unmet needs, and 3 specific improvement recommendations."""

    messages = [{"role": "user", "content": prompt}]
    try:
        reply = call_granite(messages, SYSTEM_PROMPTS["sentiment"])
        return jsonify({"sentiment": reply, "brand": brand})
    except Exception as exc:
        return jsonify({"error": str(exc)}), 500


@app.route("/api/report/generate", methods=["POST"])
def generate_report():
    """Generate a full market research report."""
    body     = request.get_json(force=True)
    topic    = body.get("topic", "")
    industry = body.get("industry", "")
    scope    = body.get("scope", "")

    prompt = f"""Generate a comprehensive market research report on: {topic}
Industry: {industry}
Scope: {scope}

Structure the report with all standard sections. Be thorough, data-aware,
and conclude with priority action items for decision-makers."""

    messages = [{"role": "user", "content": prompt}]
    try:
        reply = call_granite(messages, SYSTEM_PROMPTS["report"])
        return jsonify({"report": reply, "topic": topic, "generated_at": datetime.utcnow().isoformat()})
    except Exception as exc:
        return jsonify({"error": str(exc)}), 500


@app.route("/api/quick-insights", methods=["POST"])
def quick_insights():
    """Return rapid bullet-point market insights for a given query."""
    body  = request.get_json(force=True)
    query = body.get("query", "")

    prompt = f"""Give me 5 rapid, high-value market insights about: {query}
Format as numbered bullet points. Each insight must be specific, 
actionable, and include a supporting data signal or trend indicator."""

    messages = [{"role": "user", "content": prompt}]
    try:
        reply = call_granite(messages, SYSTEM_PROMPTS["general"])
        return jsonify({"insights": reply, "query": query})
    except Exception as exc:
        return jsonify({"error": str(exc)}), 500


if __name__ == "__main__":
    app.run(debug=True, port=5000)