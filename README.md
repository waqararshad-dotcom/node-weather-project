# node-weather-project
A backend integration application built using **Node.js** and **JavaScript ES6**. This utility connects to a live third-party Weather REST API to fetch real-time atmospheric metrics for any specified location and logs the structured outcomes persistently into a local text repository system.

---

## 🚀 Key Features & Operations
* **REST API Fetching Integration:** Performs live asynchronous HTTP requests to harvest meteorological metrics (temperature, humidity, descriptions).
* **Persistent File Logging:** Automated file system workflows append system records dynamically into `weather_log.txt` along with precise tracking timestamps.
* **Error Handling Infrastructure:** Implements stable network validation protocols to catch invalid queries or API request structural faults.

---

## 📂 Project Directory Structure

text
node-weather-project/
│
├── screenshots/          # Execution output image references
├── app.js                # Core backend logic and REST API client integration
├── package.json          # Node modules dependency mapping index
├── package-lock.json
├── weather_log.txt       # Local file storage logging generated updates
└── README.md             # Functional workspace guide and system details
💻 Local Execution Guide
Open your workspace terminal and download the required operational packages:

Bash
npm install
Trigger the application script to query and append weather metadata logs:

Bash
node app.js
