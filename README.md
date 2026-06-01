# Slovak / English Translator

A simple web page that translates between Slovak and English.

- Paste a Slovak message to read it in English.
- Write in English to get it in Slovak.
- The language is detected automatically.
- When you write a message to send in Slovak, it also shows that Slovak translated back to English, so you can check the meaning before sending.

## How it works

The whole app is one file, `index.html`. It runs entirely in the browser and uses the free MyMemory translation API, so there is no server to run and no API key needed.

## Running it

Open `index.html` in any browser, or deploy the folder to a static host such as Netlify, Vercel, Cloudflare Pages, or GitHub Pages.

## Daily limit

The free translation service allows about 5,000 characters per day per internet connection. To raise this to about 50,000, open the section at the bottom of the page and enter an email address. It is stored only in your browser.
