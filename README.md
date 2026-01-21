# AI-Powered Trip Planner for Students
*Build an AI-Powered Trip Planner Assistant* using *CrewAI, **LangChain, and **Streamlit* — a travel assistant that instantly generates personalized trip plans based on user preferences.

# 🚀 Project Overview
This project is a practical implementation of a travel planning web app that leverages AI agents to provide customized trip itineraries. It features:
- 🧠 AI-driven travel recommendations
- ✈️ Personalized itinerary generation
- 🌍 Travel preferences handling
- 📍 Destination info & suggestions
- 📱 Interactive *Streamlit* user interface

# 🧩 Problem Statement
Planning a trip is often a time-consuming and complex process. Travelers need to search multiple platforms to gather information about destinations, attractions, itineraries, budgets, and
travel schedules. This manual process can lead to information overload, inconsistent recommendations, and difficulty in creating a personalized travel plan that matches individual preferences
such as budget, interests, travel duration, and location.Existing travel planning tools are mostly static and generic, lacking intelligent decision-making and personalization. Users often
struggle to get a customized, end-to-end itinerary without investing significant effort and time.

# Objective
The objective of this project is to develop an AI-Powered Trip Planner Assistant that uses AI agents (CrewAI and LangChain) to automatically generate personalized travel itineraries based on 
user inputs. The system aims to simplify trip planning by providing smart, accurate, and customized travel recommendations through an interactive Streamlit web interface.

# 🧩 Technologies Used

| Technology      | Purpose |
|----------------|----------|
| *Python*     | Core programming language |
| *CrewAI*     | AI agent orchestration 
|
| *LangChain*  | AI workflow & reasoning |
| *Streamlit*  | Web UI for users |
| *APIs/Models*| AI models for planning logic |

## 📥 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/Simran0144/ai-trip-planner.git
cd ai-trip-planner

2. Create a Virtual Environment
python -m venv venv
source venv/bin/activate   # Linux / macOS
venv\Scripts\activate      # Windows

3. Install Dependencies
pip install -r requirements.txt

4. Configure API Keys
Create a .env file and add any required API keys:
OPENAI_API_KEY=your_api_key_here

🧠 How It Works
	1.	User Input: User enters travel preferences such as destination, dates, budget, and interests.
	2.	AI Agents: Multiple AI agents (via CrewAI + LangChain) collaborate to:
	•	Suggest key destinations
	•	Craft day-by-day plans
	•	Recommend activities, timings, and travel tips
	3.	Output: Interactive itinerary is displayed in a Streamlit UI


📌 Features
✅ Personalized trip planning
✅ Intelligent agent orchestration
✅ Clean user interface
✅ Easily extendable for more features like weather, costs, transport option


📦 Folder Structure (Example)
ai-trip-planner/
├── app.py                     # Main Streamlit app
├── agents/                    # AI agent definitions
├── utils/                     # Helper functions
├── requirements.txt
├── README.md
└── .env                       # API keys & configs
Future Improvements
	•	⚡ Add weather forecasts & real-time pricing
	•	📍 Integrate flight and hotel data APIs
	•	🌐 Multi-language support
	•	📊 Analytics dashboard for travel trends




