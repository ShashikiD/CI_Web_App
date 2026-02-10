**Personality Analyzer (Static Web App)**

A modern, responsive single-page web app that predicts personality type (Extrovert / Introvert) using a lightweight client-side scoring model. Built as a clean UI demo with smooth animations, confidence score, and a detailed trait breakdown.



Features

* AI-style client-side analysis (no backend)
* Modern UI: gradients, shadows, animations, responsive layout
* Instant prediction + confidence %
* Detailed breakdown: Extrovert vs Introvert score bars
* Privacy-first: runs 100% in the browser (no data saved)



Project Structure


web-app/

index.html    # Full app (HTML + CSS + JS in one file)

README.md     # This document



How It Works 

The app analyzes 7 behavioral inputs:

1. Time spent alone (hours/day)
2. Stage fear (Yes/No)
3. Social events per month
4. Going outside per week
5. Drained after socializing (Yes/No)
6. Friends circle size
7. Social media post frequency per week



Algorithm 

* Normalize numeric values into a 0–1 range (example: timeAlone / 24)
* Convert Yes/No answers into binary values (Yes = 1, No = 0)
* Apply a rule-based weighted scoring to calculate:

extrovertScore

introvertScore



* Convert to probability-style scores (normalized to sum to 1)
* Choose the higher score as the prediction and show confidence %

 Note: This is a simplified educational/demo model, not a clinical personality assessment.



Quick Start


1. Download or clone the project
2. Open web-app/index.html in any browser
3. Fill the form → click Analyze My Personality
4. View your result + confidence + breakdown



Deploy (GitHub Pages)


1. Push the project to GitHub
2. Go to Settings → Pages
3. Choose:
    Source: Deploy from a branch
    Branch: main (or default)
    Folder: / (or /web-app if your HTML is inside that folder)
4. Your site URL will look like:
    https://<username>.github.io/<repo>/



Customize


*Change the background theme*

Edit this in the CSS (inside <style>):

body {

 background: linear-gradient(135deg, #fef3e2 0%, #fde68a 100%);

}



*Change result card colors*


Extrovert result:

.result.extrovert {

 background: linear-gradient(135deg, #fbbf24 0%, #f59e0b 100%);

}





Introvert result:

.result.introvert {

background: linear-gradient(135deg, #ea580c 0%, #d97706 100%);

}



*Change the “accuracy” text*

Your UI currently says: “97% accuracy” in the “How It Works” card.

You can update this line inside the HTML:

<p>... predict your personality type with 97% accuracy ...</p>



**Testing**


Try these sample inputs:

Extrovert example

* Alone: 2h/day
* Stage fear: No
* Social events: 8/month
* Going outside: 5/week
* Drained after socializing: No
* Friends: 20
* Posts: 5/week



Introvert example

* Alone: 6h/day
* Stage fear: Yes
* Social events: 2/month
* Going outside: 2/week
* Drained after socializing: Yes
* Friends: 5
* Posts: 1/week



Tech Stack

HTML5 (structure)
CSS3 (UI styling + animation)
JavaScript (prediction logic + UI updates)


Privacy

No analytics, no tracking
No database, no backend
All processing happens locally in your browser


Support (Basics)

If GitHub Pages doesn’t load: re-check Settings → Pages (branch + folder)
If results don’t show: open browser Console and check for errors
If prediction feels “wrong”: model is simplified and uses fixed weights for demo purposes
