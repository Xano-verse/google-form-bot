# Google-form-bot

A script that automates filling in and submission of Google Forms using the Puppeteer library. The same script can be reused across multiple google forms with different URLs/form as long as they have the same questions.
## Prerequisites
* node.js and npm package manager

[Install Node.js and npm](https://nodejs.org/en/)

* puppeteer API
```bash
npm install puppeteer
```

## Usage

```node
node bot.js
```

---

Puppeteer works with CSS selectors and performs actions on them (clicking or typing an answer).

To get a selector, open your browser console and use the "Pick an element from the page" tool to select the element and in the HTML pane right click it. There will be a "Copy CSS Selector" option under the "Copy" option.

The CSS selectors go in fields like `await page.$$('')` or `await page.click('')` for example. Make sure you select the CSS elements that have the click or input jsaction as a property.

