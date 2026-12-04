AgriGuard 2.0

Smart agriculture platform for small-scale Indian farmers and grain storage operators. It combines storage monitoring, crop disease identification, weather-based farming guidance, and a knowledge centre in one multilingual web app.

Design Thinking CA5 project, Jain (Deemed-to-be University), Bengaluru, Academic Year 2026–2027.


Modules
Storage Protection: Monitors grain temperature, humidity and moisture against crop-specific safe limits for 51 stored products. Shows red, yellow or green risk levels, alerts, recommendations, analytics charts and PDF reports.
CropDoctor: Searches 52 crops and 135 diseases by name, category and plant part. The symptom checker ranks possible matches. Disease pages list symptoms, causes, prevention and management.
Photo analysis (demo): Upload a leaf photo to see a simulated diagnosis. It does not run a trained AI model.
Weather and Farming Guidance: Rule-based tips from manually entered season, rainfall, temperature and humidity. Links to IMD for live forecasts.
Knowledge Centre: Six searchable articles on cultivation, disease prevention, storage, handling, seasonal care and FAQs.
Farmer profile and history: Saves profile details, diagnosis history and expert requests in the browser.
Languages: English, Telugu and Hindi. Switching language keeps entered data.
Tech Stack
HTML5, CSS3 and vanilla JavaScript in one file, with no build step
Tailwind CSS (CDN) for styling
Chart.js 4.4 for charts
jsPDF 2.5.1 with jsPDF-AutoTable for PDF reports
Browser localStorage for saved data

No backend server or database is used.

Running the App
Download AgriGuard_2.0.html and rename it to index.html.
Open it in Chrome, Edge or Firefox.
Connect to the internet the first time, so the Tailwind, Chart.js and jsPDF libraries can load.

Live demo: https://claude.ai/artifact/6McdQj5fNP7zi5RgmcSeyA

Limitations
Storage readings are entered manually or with sliders. No physical sensors are connected.
Photo analysis is simulated.
Weather guidance is rule-based, not live.
Telugu and Hindi translations are drafts. A native agricultural translator has not reviewed them.
Expert assistance only records requests. It is not a consultation service.
All data stays in the browser. Clearing browser data deletes it.
Disclaimer

AgriGuard gives general guidance only. It does not replace advice from a qualified agricultural expert or your local extension office. Check product labels and local recommendations before applying any pesticide or treatment.

Future Work
Connect real IoT sensors for storage monitoring
Train and integrate an image classification model for crop diseases
Add a live weather API
Build a server-side database with user accounts
Get native-speaker review of Telugu and Hindi text
