1. Repository & Codespace Setup
Initialize your workspace directly in your terminal, Cloud Shell, or GitHub Codespaces:
# 1. Create project workspace
mkdir -p meeting-evaluator-extension
cd meeting-evaluator-extension

# 2. Scaffold Manifest V3 extension structure
mkdir -p src/content src/background src/popup src/icons
touch src/manifest.json \
      src/background/service-worker.js \
      src/content/meet-teams-bridge.js \
      src/popup/popup.html \
      src/popup/popup.js

# 3. Initialize Git repository
git init
git branch -M main


2. Core Extension Files (Manifest V3)
src/manifest.json
Matches Google Meet and Microsoft Teams web sessions, injecting the capture script into the call interface:
{
  "manifest_version": 3,
  "name": "Boardroom AI Evaluator & Meeting Trainer",
  "version": "1.0.0",
  "description": "Real-time meeting capture and AI employee evaluation bridge for Google Meet and Teams.",
  "permissions": [
    "storage",
    "activeTab"
  ],
  "host_permissions": [
    "https://meet.google.com/*",
    "https://teams.microsoft.com/*",
    "https://*.supabase.co/*"
  ],
  "background": {
    "service_worker": "src/background/service-worker.js"
  },
  "content_scripts": [
    {
      "matches": [
        "https://meet.google.com/*",
        "https://teams.microsoft.com/*"
      ],
      "js": ["src/content/meet-teams-bridge.js"],
      "run_at": "document_idle"
    }
  ],
  "action": {
    "default_popup": "src/popup/popup.html"
  }
}


src/content/meet-teams-bridge.js
Attaches a DOM observer to capture live captions (spoken dialogue) and forwards chunks to the background worker:
// Captures live captions from Google Meet or Microsoft Teams UI
function observeMeetingCaptions() {
  const targetNode = document.body;
  const config = { childList: true, subtree: true, characterData: true };

  const observer = new MutationObserver((mutations) => {
    // Google Meet caption selector fallback
    const meetCaptions = document.querySelectorAll('.iTTPOb, .bh44bd');
    // Microsoft Teams caption container fallback
    const teamsCaptions = document.querySelectorAll('[data-tid="closed-caption-text"]');

    const captions = meetCaptions.length ? meetCaptions : teamsCaptions;

    captions.forEach((node) => {
      const text = node.innerText.trim();
      if (text && !node.dataset.logged) {
        node.dataset.logged = "true";

        chrome.runtime.sendMessage({
          type: "MEETING_TELEMETRY",
          payload: {
            text: text,
            platform: window.location.hostname.includes("meet") ? "google_meet" : "ms_teams",
            timestamp: new Date().toISOString()
          }
        });
      }
    });
  });

  observer.observe(targetNode, config);
  console.log("[AI Evaluator] Meeting listener attached.");
}

window.addEventListener("load", observeMeetingCaptions);


src/background/service-worker.js
Receives transcripts and streams payloads directly to your database (e.g., Supabase / PostgreSQL REST endpoint) as a persistent service:
const DB_URL = "https://<YOUR_SUPABASE_PROJECT_ID>.supabase.co/rest/v1/meeting_logs";
const DB_ANON_KEY = "<YOUR_SUPABASE_ANON_KEY>";

chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.type === "MEETING_TELEMETRY") {
    logToDatabase(message.payload);
  }
});

async function logToDatabase(data) {
  try {
    await fetch(DB_URL, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "apikey": DB_ANON_KEY,
        "Authorization": `Bearer ${DB_ANON_KEY}`,
        "Prefer": "return=minimal"
      },
      body: JSON.stringify({
        transcript: data.text,
        platform: data.platform,
        recorded_at: data.timestamp,
        evaluation_status: "pending_review"
      })
    });
  } catch (err) {
    console.error("[Service Worker] DB push error:", err);
  }
}


3. Database Schema (Supabase / PostgreSQL)
Run this SQL migration in your database console to create the destination table for training evaluations and boardroom metrics:
CREATE TABLE meeting_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id TEXT DEFAULT 'boardroom_session',
    platform TEXT NOT NULL,
    transcript TEXT NOT NULL,
    ai_feedback JSONB DEFAULT '{}'::jsonb,
    evaluation_status TEXT DEFAULT 'pending_review',
    recorded_at TIMESTAMPTZ DEFAULT now()
);

-- Index for live analytics queries
CREATE INDEX idx_meeting_recorded_at ON meeting_logs (recorded_at DESC);


4. Local Testing in Chrome
Navigate to chrome://extensions in Google Chrome.
Toggle Developer mode in the upper-right corner.
Click Load unpacked and select your project's root folder (meeting-evaluator-extension).
Open a test call on meet.google.com or Teams, turn on captions, and watch real-time transcript events flow into your database.
5. Publishing to the Chrome Web Store
Bundle the extension:
cd meeting-evaluator-extension
zip -r ../meeting-evaluator-v1.zip . -x "*.git*"


Open the Developer Dashboard: Go to chrome.google.com/webstore/devconsole.
Register Publisher Account: Complete the one-time $5 developer registration if not previously verified.
Upload Package: Click Add new item, upload meeting-evaluator-v1.zip, and populate the Store Listing details (description, single-purpose declaration, and host permission justification).
Set Distribution: Select Private (restricted to your Google Workspace domain / trusted testers) for internal enterprise training, or Public for general availability, then click Submit for Review.
Would you like the automated GitHub Action workflow file (.github/workflows/deploy.yml) to automatically test and package the .zip file on every push to main?
