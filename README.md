# Intelligent Travel Recommendation Engine with Real-Time Flight Integration
Intelligent Travel Recommendation Engine with Real-Time Flight Integration
# 🌍 AI-Powered Travel Planner

An intelligent travel recommendation system that helps users plan trips by generating personalized itineraries, finding the cheapest flights, and suggesting hotels, restaurants, and activities using AI.

The application integrates real-time flight data with AI-powered agents to create a complete travel plan based on user preferences such as budget, trip duration, travel theme, and activity interests.

---

## 🚀 Features

* ✈️ Real-time flight search using SerpAPI
* 🧠 AI-powered travel recommendations using Gemini
* 🗺️ Automatic itinerary generation
* 🏨 Hotel and restaurant suggestions
* 🎭 Travel themes (Couple, Family, Adventure, Solo)
* 📅 Trip duration and date planning
* 💰 Budget-based travel planning
* 🎒 Travel preparation checklist
* 🌐 Interactive web interface using Streamlit

---

## 🛠️ Technologies Used

* Python
* Streamlit – Interactive web UI
* Gemini AI (Google) – AI reasoning and itinerary generation
* SerpAPI – Real-time flight search
* Agno Agent Framework – Multi-agent AI architecture
* JSON – Data handling

---

## 🧠 AI Agent Architecture

The project uses multiple AI agents to divide tasks efficiently.

### 1️⃣ Researcher Agent

* Collects information about the destination
* Finds attractions, culture, and safety tips
* Suggests activities based on user interests

### 2️⃣ Planner Agent

* Creates a structured travel itinerary
* Organizes activities across trip days
* Optimizes travel schedule

### 3️⃣ Hotel & Restaurant Finder Agent

* Finds highly rated hotels
* Suggests restaurants near attractions
* Prioritizes based on budget and ratings

---

## 📦 Installation

### 1️⃣ Clone the Repository

git clone https://github.com/yourusername/ai-travel-planner.git
cd ai-travel-planner

### 2️⃣ Install Dependencies

pip install -r requirements.txt

If requirements.txt is not available, install manually:

pip install streamlit serpapi agno google-generativeai

---

## 🔑 API Keys Setup

You need two API keys.

### SerpAPI Key

Used for flight search.

### Google Gemini API Key

Used for AI agents.

Add them in the code:

SERPAPI_KEY = "your_serpapi_key"
GOOGLE_API_KEY = "your_gemini_api_key"

---

## ▶️ Running the Application

Run the Streamlit application:

streamlit run app.py

Then open the browser at:

http://localhost:8501

---

## 🖥️ How It Works

1. User enters

   * Departure city
   * Destination
   * Travel dates
   * Budget
   * Travel theme
   * Preferred activities

2. The system

   * Fetches real-time flight data
   * Uses AI agents to research destinations
   * Finds hotels and restaurants
   * Generates a personalized itinerary

3. The application displays

   * Cheapest flights
   * Hotel & restaurant suggestions
   * Day-by-day travel plan

---

## 📊 Example Use Case

Example trip planning:

Source: Mumbai (BOM)
Destination: Delhi (DEL)
Trip Duration: 5 days
Travel Theme: Adventure Trip
Budget: Standard

The AI generates:

* Cheapest flight options
* Hotels near attractions
* Restaurant recommendations
* Complete travel itinerary

---

## 🔮 Future Improvements

* Weather-based travel suggestions
* Flight price prediction
* Google Maps integration
* Hotel booking APIs
* Multi-city trip planning
* Mobile application version

---

## 👨‍💻 Author

Developed as an **Agentic AI project for intelligent travel planning** combining real-time data with AI-powered decision making.

---

## 📜 License

This project is for educational and research purposes.
