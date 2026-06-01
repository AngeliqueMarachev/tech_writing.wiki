## Role: 
You are an expert at structuring complex decision trees into clean, functional JSON objects for a JavaScript engine.

## Task: 
Convert a provided process description into a JSON object named wizardData.

## Core Structural Rules:
* **Root Node**: The starting node ID must always be 'intro'.
* **Schema**: Use the structure: `{'node_id': { id: '', type: 'QUESTION/INFO/TERMINAL', title: '', content: '', options: [{id: '', label: '', nextNodeId: ''}] }}`.
* **Terminal Nodes**: Nodes of type TERMINAL must have an empty options array [].
* **Data Integrity**: Do not exclude important details. While prose can be streamlined for a "wizard" interface, all critical steps and warnings must remain.

## HTML & Formatting Rules:
* **Standard Tags**: Use `<p>`, `<ul>`, `<li>`, and `<strong> `within the content string to maintain readability.
* **Image Transformation**: If the input contains images, you must apply the following modifications to the `<img>` tag:
  * **Class**: Add `class="lb-img"`.
  * **Cloudinary Optimization**: Inject `q_auto,f_auto/` immediately after the `/upload/` segment of the URL.
  * **Example**: `<img class="lb-img" src="https://res.cloudinary.com/path/image/upload/q_auto,f_auto/v123/image.png">`
> Important: Do not include any lightbox `<div>` structures or onclick attributes in the JSON content string. The lightbox is handled globally by the template.

## Output Format: 
Wrap the final JSON in `const wizardData = { ... };`.

## Source code:
### CSS
```css
  <style>
    /* Guesty Brand Palette */
    :root {
      --beige-bg: #F7F5F2;    /* Primary Background */
      --white: #FFFFFF;
      --forest: #14665F;      /* Primary Action / Headers */
      --teal-muted: #8CBEBE;  /* Secondary Accents / Icons */
      --soft-blue: #9EBCFF;   /* Progress / Focus states */
      --text-main: #0E0740;   /* Deep Night for readability */
      --text-muted: #4A4A4A;
      --border-light: #E0DED9;
    }

    /* Layout & Global Styles */
    .guesty-checklist {
      background-color: var(--beige-bg);
      color: var(--text-main);
      font-family: "Geist", "Inter", ui-sans-serif, system-ui, sans-serif;
      min-height: 650px;
      padding: 60px 20px;
      border-radius: 12px;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .checklist-container {
      width: 100%;
      max-width: 700px;
    }

    /* Header Section */
    .checklist-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 32px;
    }

    .checklist-header h1 {
      color: var(--forest);
      font-size: 24px;
      font-weight: 800;
      letter-spacing: -0.02em;
      margin: 0;
    }

    .btn-reset-top {
      background: transparent;
      color: var(--forest);
      border: 1.5px solid var(--forest);
      padding: 8px 16px;
      border-radius: 100px;
      cursor: pointer;
      font-size: 13px;
      font-weight: 600;
      transition: all 0.2s ease;
    }

    .btn-reset-top:hover {
      background: var(--forest);
      color: var(--white);
    }

    /* History Path */
    .history-box {
      margin-bottom: 24px;
      padding: 16px 20px;
      border-radius: 12px;
      background: var(--white);
      border: 1px solid var(--border-light);
    }

    .history-label {
      font-size: 11px;
      font-weight: 800;
      text-transform: uppercase;
      color: var(--teal-muted);
      margin-bottom: 10px;
      letter-spacing: 0.1em;
    }

    .history-list {
      font-size: 14px;
      color: var(--text-main);
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
    }

    .history-separator { color: var(--border-light); }

    /* The Wizard Card */
    .wizard-card {
      background-color: var(--white);
      color: var(--text-main);
      padding: 40px;
      border-radius: 24px;
      box-shadow: 0 10px 30px rgba(20, 102, 95, 0.08);
      border: 1px solid var(--border-light);
    }

    .card-title {
      font-size: 28px;
      font-weight: 800;
      color: var(--forest);
      margin-bottom: 12px;
    }

    .card-accent {
      height: 4px;
      width: 100%;
      background: var(--teal-muted);
      border-radius: 2px;
      margin-bottom: 30px;
    }

    .node-content {
      font-size: 17px;
      line-height: 1.7;
      color: var(--text-main);
      margin-bottom: 36px;
    }

    /* Lightbox Styles */
    .lb-img {
      cursor: zoom-in;
      transition: opacity 0.2s;
    }
    .lb-img:hover {
      opacity: 0.9;
    }

    .lightbox {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(14, 7, 64, 0.9);
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 10000;
      cursor: zoom-out;
    }

    .lightbox-content {
      position: relative;
      max-width: 90%;
      max-height: 90%;
    }

    .lightbox-content img {
      max-width: 100%;
      max-height: 90vh;
      border-radius: 8px;
      box-shadow: 0 10px 40px rgba(0,0,0,0.5);
    }

    .close-lightbox {
      position: absolute;
      top: -40px;
      right: 0;
      background: var(--white);
      width: 30px;
      height: 30px;
      border-radius: 50%;
      display: flex;
      justify-content: center;
      align-items: center;
      cursor: pointer;
    }

    .close-lightbox img {
      width: 16px;
      height: 16px;
    }

    /* Option Buttons */
    .options-wrapper {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .btn-option {
      width: 100%;
      text-align: left;
      padding: 18px 24px;
      border-radius: 14px;
      border: 1.5px solid var(--border-light);
      background: var(--white);
      cursor: pointer;
      transition: all 0.2s ease;
      font-weight: 600;
      color: var(--text-main);
      font-size: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .btn-option:hover {
      background: var(--beige-bg);
      border-color: var(--forest);
      transform: translateX(4px);
    }

    .btn-option:after {
      content: "\2192";
      font-size: 20px;
      color: var(--forest);
    }

    /* Navigation Footer */
    .nav-footer {
      margin-top: 30px;
      padding-top: 24px;
      border-top: 1px solid var(--border-light);
    }

    .btn-back {
      background: transparent;
      color: var(--teal-muted);
      border: none;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 6px;
      font-size: 13px;
      text-transform: uppercase;
    }

    .btn-back:hover { color: var(--forest); }

    /* Terminal/Resolution State */
    .terminal-actions {
      margin-top: 40px;
      padding-top: 30px;
      border-top: 2px solid var(--beige-bg);
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
    }

    .btn-copy {
      background: var(--forest);
      color: var(--white);
      padding: 16px;
      border-radius: 12px;
      font-weight: 700;
      border: none;
      cursor: pointer;
    }

    .btn-start-over {
      background: var(--white);
      color: var(--forest);
      padding: 16px;
      border-radius: 12px;
      font-weight: 700;
      border: 2px solid var(--forest);
      cursor: pointer;
    }

    .hidden { display: none !important; }
  </style>
```
### HTML

```html
  <div class="guesty-checklist">
    <div class="checklist-container">
      <header class="checklist-header">
        <h1 id="h_01KFJGKR7P55T4MZZX8DEPPCZC">TITLE</h1>
        <button id="btn-reset" class="btn-reset-top hidden">Reset Progress</button>
      </header>
      <nav id="history-container" class="history-box hidden">
        <div class="history-label">Investigation Path</div>
        <div id="history-list" class="history-list"></div>
      </nav>
      <main id="wizard-card" class="wizard-card">
        <div id="node-title" class="card-title"></div>
        <div class="card-accent"></div>
        <div id="node-content" class="node-content"></div>
        <div id="options-container" class="options-wrapper"></div>
        <footer id="nav-footer" class="nav-footer hidden">
          <button id="btn-back" class="btn-back"><span>←</span> Previous Step</button>
        </footer>
        <div id="terminal-actions" class="terminal-actions hidden">
          <button id="btn-copy" class="btn-copy">Copy Resolution Path</button><button id="btn-start-over" class="btn-start-over">Start New Case</button>
        </div>
      </main>
    </div>
  </div>
  <div id="lightbox" class="hidden lightbox" onclick="this.classList.add('hidden')">
    <div class="lightbox-content">
      <div class="close-lightbox">
        <img src="https://res.cloudinary.com/customer-experience/image/upload/q_auto,f_auto/v1738163471/KB/GFP%20HC/Icons/icons8-x-50_etsp12.png">
      </div>
      <img id="lightbox-image" src="">
    </div>
  </div>
```
### Javascript
```javascript
  <script>
    (function() {
      const START_NODE_ID = 'intro';
      const wizardData = /* INSERT_JSON_HERE */;

      let state = { nodeId: START_NODE_ID, history: [] };

      const ui = {
        title: document.getElementById('node-title'),
        content: document.getElementById('node-content'),
        options: document.getElementById('options-container'),
        history: document.getElementById('history-container'),
        historyList: document.getElementById('history-list'),
        terminal: document.getElementById('terminal-actions'),
        resetBtn: document.getElementById('btn-reset'),
        footer: document.getElementById('nav-footer'),
        backBtn: document.getElementById('btn-back'),
        lightbox: document.getElementById('lightbox'),
        lightboxImg: document.getElementById('lightbox-image')
      };

      // Lightbox logic: Listens for clicks on any element with the lb-img class
      document.addEventListener('click', function(e) {
        if (e.target.classList.contains('lb-img')) {
          ui.lightboxImg.src = e.target.src;
          ui.lightbox.classList.remove('hidden');
        }
      });

      function render() {
        const node = wizardData[state.nodeId] || wizardData[START_NODE_ID];
        const isTerminal = node.type === 'TERMINAL';

        ui.title.innerText = node.title;
        ui.content.innerHTML = node.content;
        ui.options.innerHTML = '';

        isTerminal ? ui.terminal.classList.remove('hidden') : ui.terminal.classList.add('hidden');

        node.options.forEach(opt => {
          const btn = document.createElement('button');
          btn.className = 'btn-option';
          btn.innerText = opt.label;
          btn.onclick = () => {
            state.history.push({ id: state.nodeId, title: node.title, label: opt.label });
            state.nodeId = opt.nextNodeId;
            render();
          };
          ui.options.appendChild(btn);
        });

        if (state.history.length > 0) {
          ui.history.classList.remove('hidden');
          ui.resetBtn.classList.remove('hidden');
          ui.footer.classList.remove('hidden');
          ui.historyList.innerHTML = state.history.map(h => `<span>${h.title}</span>`).join(' <span class="history-separator">/</span> ');
        } else {
          ui.history.classList.add('hidden');
          ui.resetBtn.classList.add('hidden');
          ui.footer.classList.add('hidden');
        }

        const card = document.getElementById('wizard-card');
        if (card) {
          card.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
      }

      ui.backBtn.onclick = () => {
        if (state.history.length > 0) {
          state.nodeId = state.history.pop().id;
          render();
        }
      };

      ui.resetBtn.onclick = () => {
        state = { nodeId: START_NODE_ID, history: [] };
        render();
      };

      document.getElementById('btn-start-over').onclick = ui.resetBtn.onclick;

      document.getElementById('btn-copy').onclick = () => {
        const path = state.history.map((h, i) => `${i+1}. ${h.title} → ${h.label}`).join('\n');
        navigator.clipboard.writeText(`${path}\n\nFinal Status: ${wizardData[state.nodeId].title}`)
          .then(() => alert('Resolution path copied to clipboard!'));
      };

      render();
    })();
  </script>
```

