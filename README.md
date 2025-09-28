web -voyager

 Web Navigator AI Agent 


---------------------------------------------------------------------------------------------------------
 a) Problem Statement Reference

Problem Statement Chosen:
Web Navigator AI Agent – A localfirst intelligent web assistant that accepts text or voice instructions, automates browsing on websites like Amazon and Meesho, and returns structured search results.

Reason for Choosing the Problem Statement:

 To simplify and speed up web browsing using natural language instructions.
 To integrate frontend, backend, AI/LLM, and web automation for a realworld solution.
 To demonstrate skills in Python, Flask, Playwright, and local AI models.
 Provides handson experience with voice input, dynamic UI updates, and structured data extraction.

---------------------------------------------------------------------------------------------------------

 b) Solution Overview

Proposed Approach:
Develop a local AIpowered web agent that can interpret user instructions, perform automated browsing tasks, extract information, and display results in an interactive and structured format.

Key Features / Modules:

 Text input and voice input via microphone.
 Multisource search: general web search, Amazon, and Meesho.
 Structured display of results including title, image, price, rating, and description.
 CSV export of results for offline use.
 Localfirst architecture – runs entirely on the user’s machine without cloud dependencies.
 Optional dark mode and responsive UI design.


---------------------------------------------------------------------------------------------------------
 c) System Architecture

Conceptual Workflow:

[User Input: Text / Voice]
          │
          ▼
[Frontend: HTML / CSS / JS]
          │
          ▼
[Backend Flask API Endpoint]
          │
          ▼
[Instruction Parsing via Local LLM / Ollama]
          │
          ▼
[Browser Automation: Playwright Scraping]
          │
          ▼
[Process & Format Data → JSON / CSV]
          │
          ▼
[Render Results on Frontend]


Data Flow Explanation:

1. User enters query via text or voice.
2. Frontend sends query to backend Flask endpoint.
3. Backend uses local LLM to parse instructions into structured actions.
4. Browser automation fetches data from websites or search engines.
5. Extracted data is processed into JSON objects and optionally exported as CSV.
6. Frontend dynamically displays results with interactive cards and optional pagination.


---------------------------------------------------------------------------------------------------------
 d) Technology Stack

Backend:

 Python (Flask) – API endpoints and task processing
 Local LLM (Ollama / GPT4All / HF LLaMA) – instruction parsing

Frontend:

 HTML, CSS, JavaScript
 Dynamic rendering with animations for results display
 Voice input via Web Speech API

Databases / Storage:

 Optional: JSON / localStorage for task history
 CSV export for offline record

Browser Automation:

 Playwright (synchronous API) – web scraping, search automation

APIs / Libraries:

 SERPAPI for general searches (optional, requires API key)
 BeautifulSoup4 for DOM parsing (optional)
 Pandas for CSV export


---------------------------------------------------------------------------------------------------------
 e) Algorithms & Models

Algorithms Used:

 Instruction parsing via local LLM – converts natural language to structured JSON for tasks.
 Web scraping via Playwright – fetches results from Amazon, Meesho, or Google.
 Voicetotext conversion – Web Speech API for microphone input.
 DOM parsing and dynamic rendering for structured display.

Reason for Choice:

 LLM provides flexible interpretation of user instructions.
 Playwright allows headless and crossbrowser automation.
 Web Speech API is lightweight and works offline.

Model Training & Testing:

 Uses pretrained LLMs; no custom training required.
 Manual testing conducted for CLI commands, browser scraping, and UI rendering.


--------------------------------------------------------------------------------------------------------
 f) Data Handling

Data Sources:

 Google / SERPAPI for general search results
 Amazon API or site scraping
 Meesho site scraping

Preprocessing Methods:

 Extract essential fields: title, link, image, price, rating, description.
 Remove unnecessary HTML tags and sanitize text.

Storage / Pipeline:

 JSON or CSV for structured output
 Optional caching in localStorage for task history
 Pipeline: User Input → Backend → Instruction Parsing → Browser Automation → JSON Processing → Frontend Rendering


---------------------------------------------------------------------------------------------------------
 g) Implementation Plan

Initial Setup:

 Configure Python environment, install dependencies (Flask, Playwright, GPT4All/Ollama).
 Set up HTML/CSS/JS frontend layout.
 Configure microphone input and backend endpoints.

Core Module Development:

 Text and voice input handling
 LLM instruction parsing module
 Browser automation with Playwright
 JSON/CSV data formatting and export
 Interactive frontend with animations and optional dark mode

Integration & Testing:

 Test LLM parsing, browser automation, and data extraction
 Validate voicetotext accuracy
 Test frontend rendering and pagination

Final Deployment:

 Fully functional offline web agent
 Optimized for local machine execution
 Responsive UI compatible with multiple devices

---------------------------------------------------------------------------------------------------------

 h) Performance & Validation

Evaluation Metrics:

 Response time for LLM instruction parsing
 Accuracy of browserextracted data
 Voice recognition correctness
 Smoothness and responsiveness of UI

Testing Strategy:

 Manual testing with multiple user instructions
 Voice input tested across different accents
 Crossbrowser compatibility checks
 Mobile and desktop responsiveness validation

---------------------------------------------------------------------------------------------------------

 i) Deployment & Scalability

Deployment Plan:

 Frontend hosted locally or on static hosting (Netlify/GitHub Pages)
 Backend Flask app runs on local machine or cloud (optional)
 API keys stored in `.env` and accessed securely

Scalability Considerations:

 Caching and local storage to reduce repeated scraping
 Lazy loading for “Show More” results
 Modular code design for adding new websites or LLM models