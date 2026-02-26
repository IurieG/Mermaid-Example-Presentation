---
theme: seriph
background: https://cover.sli.dev
title: Mermaid Diagrams
info: |
  ## Mermaid Diagrams
  From Code to Visual Clarity
class: text-center
transition: slide-left
mdc: true
---

# Mermaid Diagrams

From Code to Visual Clarity

---
layout: center
class: text-center
---

# What is Mermaid?

---
layout: two-cols
layoutClass: gap-12
---

# Basics

- 📝 **Text-based** — define diagrams in Markdown-like syntax
- 🌐 **Open Source** — JavaScript library, free to use
- ⚡ **No design tools** — write code, get diagrams instantly
- 🔗 **Widely supported** — GitHub, Copilot, Notion, Confluence & more

::right::

<div v-click="[0,1]">

````md
```mermaid
flowchart TD
    A[Write Mermaid Code] --> B{Render Engine}
    B --> C[Flowchart]
    B --> D[Sequence Diagram]
    B --> E[Class Diagram]
```
````

</div>

<div v-click="1">

```mermaid
flowchart TD
    A[Write Mermaid Code] --> B{Render Engine}
    B --> C[Flowchart]
    B --> D[Sequence Diagram]
    B --> E[Class Diagram]
```

</div>

::left::
<div v-click="2">
  <pre style=" width: 140%; margin-left:100px; margin-top: 45px; background-color: #d5c9c9">
  mermaid
    flowchart TD
        A[Write Mermaid Code] --> B{Render Engine}
        B --> C[Flowchart]
        B --> D[Sequence Diagram]
        B --> E[Class Diagram]

  </pre>
</div>

---
layout: center
class: text-center
---

# View and edit Mermaid Diagram

---

# Mermaid Live Editor

Paste, edit and preview any Mermaid diagram instantly in the browser — no installation needed.

🔗 [mermaid.ai](https://mermaid.ai/play)
<br>
🔗 [draw.io](app.diagrams.net)


<br>

**What you can do:**

- Paste the mermaid code and see it render live
- Tweak the diagram and get instant visual feedback
- Export as SVG or PNG
- Share diagrams via a permalink

---
layout: center
class: text-center
---

# Create Mermaid Diagram

---

# Live Demo

<div class="flex items-center justify-center h-60 text-2xl text-gray-400 border-2 border-dashed border-gray-300 rounded-xl mt-8">
  → Generating Diagrams with GitHub Copilot
</div>

<!--
LIVE DEMO STEPS:
1. Open the just-hire project in VS Code
2. Pick a feature or module to diagram (e.g. job application flow)
3. Ask GitHub Copilot (Chat or inline):
   "Generate a Mermaid flowchart for the job application process in this project"
4. Show Copilot generating the Mermaid code
5. Preview the diagram (e.g. in a Markdown preview or Slidev)
-->

---
layout: center
class: text-center
---

# Display Mermaid Diagram in Confluence

---
layout: two-cols
layoutClass: gap-12
---

# Mermaid Diagrams Viewer

Plugin to render Mermaid code as visual diagrams directly inside Confluence pages.

::left::
🔗 [Mermaid Diagrams Viewer — Atlassian Marketplace](https://marketplace.atlassian.com/apps/1232887/mermaid-diagrams-viewer?hosting=cloud&tab=overview)

::right::
**How to use it**

1. Extension already installed by Office-IT
2. Open or create a Confluence page
3. Insert an Expand via /expand command
4. Paste your Mermaid code into the expand
5. Call mermaid plugin via /mermaid command
6. the diagram renders automatically

<br>

**Benefits**

- no more uploading of images
- no more links sharing
- mermaid code is extendable

---

# Live Demo

<div class="flex items-center justify-center h-60 text-2xl text-gray-400 border-2 border-dashed border-gray-300 rounded-xl mt-8">
  → Embed Mermaid Diagram in Confluence
</div>

---
layout: center
---

# Sources

### Mermaid => https://mermaid.ai/open-source/intro/
### Slidev  => https://sli.dev/guide/
