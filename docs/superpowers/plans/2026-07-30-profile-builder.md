# Profile Builder Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build `profile-builder.html` — a 7-step "Profile Builder" wizard with a horizontal stepper (blue, matching site branding) and a fully working "Personal Info" first step; remaining 6 steps show a "coming soon" placeholder.

**Architecture:** Single static HTML file (no build step, no framework), following the exact pattern already used by `apply.html` in this repo: inline `<style>`, inline `<script>`, plain JS state object, template-string rendering into `innerHTML`. No backend, no persistence — in-memory only, resets on refresh (per approved spec).

**Tech Stack:** Plain HTML/CSS/JS. Fonts: Plus Jakarta Sans (existing), Noto Nastaliq Urdu (new, for Urdu labels), Material Symbols Outlined (new, for field icons — icon names must match exactly: `add_a_photo`, `badge`, `person`, `wc`, `family_history`, `person_heart`, `calendar_today`, `loyalty`, `id_card`, `calendar_month`, `event_busy`, `auto_stories`, `public`, `location_city`, `mail`, `accessible`, `medical_information`, `home_pin`, `house`, `summarize`, `visibility`).

## Global Constraints

- No backend/network calls — this is a UI-only demo, matching `apply.html`'s current state.
- No data persistence across refresh (in-memory only, per approved spec).
- Reuse existing design tokens from `apply.html`'s `:root` CSS variables (`--ink`, `--muted`, `--line`, `--bg`, `--card`, `--brand`, `--brand-dark`, `--brand-soft`, `--green`, `--green-soft`, `--red`, `--red-soft`, `--amber`, `--amber-soft`, `--shadow`) — do not invent a new palette.
- Bilingual labels format: `English / اردو`, Urdu rendered in Noto Nastaliq Urdu.
- Required fields marked with `<span class="req">*</span>` (existing convention).
- No test framework exists in this repo (static site, no `package.json`) — verification steps are manual browser checks, not automated tests. This is an intentional adaptation of TDD process to the existing codebase, not a shortcut.

---

### Task 1: Page shell — nav, fonts, base styles, containers

**Files:**
- Create: `profile-builder.html`
- Modify: `apply.html` (nav link `Profile Builder`)
- Modify: `index.html` (nav link `Profile Builder`)

**Interfaces:**
- Produces: `profile-builder.html` with empty containers `#stepper` and `#stepBody`, and buttons `#btnBack` / `#btnContinue` / `#gateMsg` wired to global functions `prevStep()` and `nextStep()` (defined in Task 2). Task 1 stubs these three functions as empty no-ops so the page doesn't error before Task 2 lands.

- [ ] **Step 1: Create `profile-builder.html` with nav, fonts, base CSS, and placeholder script**

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Profile Builder — PKLI Careers</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Noto+Nastaliq+Urdu:wght@400;700&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20,400,0,0" rel="stylesheet">
<style>
  :root{
    --ink:#0f1729;--muted:#64748b;--line:#e7ebf2;--bg:#f5f7fb;--card:#fff;
    --brand:#2563eb;--brand-dark:#1d4ed8;--brand-soft:#eff4ff;
    --green:#16a34a;--green-soft:#f0fdf4;--red:#dc2626;--red-soft:#fef2f2;--amber:#f59e0b;--amber-soft:#fffbeb;
    --violet:#7c3aed;--violet-soft:#f5f3ff;
    --shadow:0 1px 2px rgba(15,23,41,.04),0 8px 24px rgba(15,23,41,.05);
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{font-family:'Plus Jakarta Sans',system-ui,sans-serif;background:var(--bg);color:var(--ink);-webkit-font-smoothing:antialiased;line-height:1.5}
  a{color:inherit;text-decoration:none}
  .wrap{max-width:1140px;margin:0 auto;padding:0 24px}
  button,input,select,textarea{font-family:inherit}
  .material-symbols-outlined{font-variation-settings:'FILL' 0,'wght' 400,'GRAD' 0,'opsz' 20;font-size:20px;vertical-align:middle}

  /* Nav */
  nav{background:var(--card);border-bottom:1px solid var(--line);position:sticky;top:0;z-index:20}
  .nav-inner{display:flex;align-items:center;gap:36px;height:66px;max-width:1140px;margin:0 auto;padding:0 24px}
  .logo{display:flex;align-items:center;gap:10px;font-weight:800;font-size:18px;letter-spacing:-.02em}
  .logo-mark{width:34px;height:34px;border-radius:10px;background:linear-gradient(135deg,var(--brand),#60a5fa);display:grid;place-items:center;color:#fff;font-size:15px;flex:none}
  .logo small{display:block;font-size:10px;font-weight:600;color:var(--muted);margin-top:1px}
  .nav-links{display:flex;gap:26px;font-size:14.5px;font-weight:500;color:#475569}
  .nav-links a{padding:4px 0;border-bottom:2px solid transparent}
  .nav-links a:hover{color:var(--brand)}
  .nav-links a.active{color:var(--ink);font-weight:700;border-bottom-color:var(--brand)}
  .nav-right{margin-left:auto;display:flex;align-items:center;gap:10px}
  .btn-login{height:40px;padding:0 18px;border:1px solid var(--line);border-radius:10px;background:#fff;color:#475569;font:inherit;font-weight:700;font-size:13.5px;cursor:pointer}
  .btn-login:hover{border-color:#cbd5e1}
  .btn-signup{height:40px;padding:0 20px;border:0;border-radius:10px;background:var(--brand);color:#fff;font:inherit;font-weight:700;font-size:13.5px;cursor:pointer}
  .btn-signup:hover{background:var(--brand-dark)}

  .pb-head{margin-top:22px}
  .pb-head h1{font-size:22px;font-weight:800;letter-spacing:-.02em}
  .pb-head p{font-size:13px;color:var(--muted);margin-top:4px}

  .section{background:var(--card);border:1px solid var(--line);border-radius:16px;box-shadow:var(--shadow);margin-top:20px;overflow:hidden}
  .section .sbody{padding:22px 24px}

  .foot-space{height:50px}

  /* STEPPER-CSS-MARKER (Task 2 inserts stepper styles above this line) */

  /* FORM-CSS-MARKER (Task 3 inserts form field styles above this line) */

  /* FILE-CSS-MARKER (Task 3 inserts file upload + lightbox styles above this line) */

  @media(max-width:960px){ .nav-links{display:none} }
</style>
</head>
<body>

<nav><div class="nav-inner">
  <div class="logo"><span class="logo-mark">◆</span><span>PKLI&amp;RC<small>Careers Portal</small></span></div>
  <div class="nav-links">
    <a href="index.html">Find Jobs</a>
    <a href="profile-builder.html" class="active">Profile Builder</a>
    <a href="#">My Applications</a>
    <a href="#">Profile Overview</a>
  </div>
  <div class="nav-right"><button class="btn-login">Log in</button><button class="btn-signup">Sign up</button></div>
</div></nav>

<div class="wrap">
  <div class="pb-head">
    <h1>Build Your Profile</h1>
    <p>Complete each step to create your full candidate profile.</p>
  </div>

  <div class="stepper" id="stepper"></div>

  <section class="section" style="margin-top:20px">
    <div class="sbody" id="stepBody"></div>
    <div class="sbody" style="padding-top:0">
      <div class="step-actions">
        <button class="btn-back" id="btnBack" onclick="prevStep()">← Back</button>
        <div style="flex:1"></div>
        <div class="step-gate-msg" id="gateMsg"></div>
        <button class="btn-continue" id="btnContinue" onclick="nextStep()">Continue →</button>
      </div>
    </div>
  </section>

  <div class="foot-space"></div>
</div>

<script>
/* STEPPER-JS-MARKER (Task 2 inserts STEPS, state, renderStepper, goToStep, prevStep, nextStep, renderStepBody, placeholderTemplate above this line) */

/* FORM-JS-MARKER (Task 3 & 4 insert field helpers, personalInfoTemplate, file handling, validatePersonal above this line) */

function prevStep(){}
function nextStep(){}

document.getElementById('stepBody').innerHTML = '<div style="padding:40px;text-align:center;color:var(--muted)">Loading…</div>';
</script>
</body>
</html>
```

- [ ] **Step 2: Wire the "Profile Builder" nav link in `apply.html`**

In `apply.html`, find this line (around line 152):

```html
    <a href="#">Profile Builder</a>
```

Replace with:

```html
    <a href="profile-builder.html">Profile Builder</a>
```

- [ ] **Step 3: Wire the "Profile Builder" nav link in `index.html`**

Search `index.html` for the nav-links block and find the line:

```html
    <a href="#">Profile Builder</a>
```

Replace with:

```html
    <a href="profile-builder.html">Profile Builder</a>
```

(If `index.html`'s nav also marks "Find Jobs" as `active`, leave that as-is — `profile-builder.html` has its own nav copy with "Profile Builder" active.)

- [ ] **Step 4: Manual verification**

Open `profile-builder.html` directly in a browser (double-click the file, or `start profile-builder.html` on Windows). Confirm:
- Nav bar renders identically in style to `apply.html`, with "Profile Builder" shown as the active link.
- Page shows "Build Your Profile" heading and a "Loading…" placeholder where the stepper/step body will go.
- No console errors (open DevTools console — `prevStep`/`nextStep` are stubbed no-ops so clicking Back/Continue does nothing yet; that's expected at this stage).
- From `apply.html` and `index.html`, click "Profile Builder" in the nav and confirm it navigates to `profile-builder.html`.

- [ ] **Step 5: Commit**

```bash
git add profile-builder.html apply.html index.html
git commit -m "Add Profile Builder page shell with nav and base styles"
```

---

### Task 2: Stepper component + step navigation logic

**Files:**
- Modify: `profile-builder.html` (insert at `STEPPER-CSS-MARKER` and `STEPPER-JS-MARKER`, replace stub `prevStep`/`nextStep` from Task 1)

**Interfaces:**
- Consumes: `#stepper`, `#stepBody`, `#btnBack`, `#btnContinue`, `#gateMsg` DOM ids from Task 1.
- Produces: global `state` object (`state.currentStep`, `state.maxReached`, `state.personal`), `STEPS` array, `renderStepper()`, `renderStepBody()`, `goToStep(id)`, `prevStep()`, `nextStep()`, `placeholderTemplate(step)`. Task 3/4 read `state.personal` and call `renderStepBody()` after mutating it.
- `validatePersonal()` is referenced by `nextStep()` here but implemented in Task 4 — Task 2 stubs it as `function validatePersonal(){ return {ok:true, missing:[]}; }` so Task 2 is independently testable (Continue always succeeds on step 1 until Task 4 adds real validation).

- [ ] **Step 1: Insert stepper CSS at `STEPPER-CSS-MARKER`**

Replace:
```html
  /* STEPPER-CSS-MARKER (Task 2 inserts stepper styles above this line) */
```
with:
```html
  .stepper{background:var(--card);border:1px solid var(--line);border-radius:16px;box-shadow:var(--shadow);margin-top:22px;padding:24px 28px;overflow-x:auto}
  .stepper-track{display:flex;align-items:flex-start;gap:0;min-width:900px}
  .step{flex:1;display:flex;flex-direction:column;align-items:center;text-align:center;position:relative;padding:0 8px}
  .step:not(:last-child)::after{content:'';position:absolute;top:19px;left:calc(50% + 24px);right:calc(-50% + 24px);height:2px;background:var(--line);z-index:0}
  .step.done:not(:last-child)::after{background:var(--brand)}
  .step-circle{width:38px;height:38px;border-radius:50%;background:#fff;border:2px solid var(--line);display:grid;place-items:center;font-weight:800;font-size:13px;color:var(--muted);position:relative;z-index:1;margin-bottom:10px}
  .step.done .step-circle{background:var(--brand);border-color:var(--brand);color:#fff}
  .step.current .step-circle{background:#fff;border-color:var(--brand);color:var(--brand);box-shadow:0 0 0 4px var(--brand-soft)}
  .step-title{font-size:12.5px;font-weight:800;color:var(--ink)}
  .step-sub{font-size:10.5px;color:var(--muted);margin-top:2px;max-width:120px}
  .step-status{font-size:9.5px;font-weight:800;letter-spacing:.04em;text-transform:uppercase;margin-top:6px;color:var(--muted)}
  .step.done .step-status{color:var(--brand)}
  .step.current .step-status{color:var(--brand-dark)}
  .step.clickable{cursor:pointer}
  .step.disabled{opacity:.55;cursor:not-allowed}

  .step-actions{display:flex;justify-content:space-between;align-items:center;margin-top:22px}
  .btn-back{height:46px;padding:0 22px;border:1px solid var(--line);border-radius:10px;background:#fff;color:#475569;font:inherit;font-weight:700;font-size:14px;cursor:pointer}
  .btn-continue{height:46px;padding:0 26px;border:0;border-radius:10px;background:var(--brand);color:#fff;font:inherit;font-weight:800;font-size:14px;cursor:pointer}
  .btn-continue:disabled{background:#cbd5e1;cursor:not-allowed}
  .step-gate-msg{font-size:12px;color:var(--red);font-weight:600}
  .placeholder-card{padding:60px 24px;text-align:center;color:var(--muted)}
  .placeholder-card .material-symbols-outlined{font-size:44px;color:var(--brand);margin-bottom:14px}

  /* STEPPER-CSS-MARKER (Task 2 inserts stepper styles above this line) */
```

- [ ] **Step 2: Insert stepper + navigation JS at `STEPPER-JS-MARKER`, remove stub `prevStep`/`nextStep`**

Replace:
```html
/* STEPPER-JS-MARKER (Task 2 inserts STEPS, state, renderStepper, goToStep, prevStep, nextStep, renderStepBody, placeholderTemplate above this line) */

/* FORM-JS-MARKER (Task 3 & 4 insert field helpers, personalInfoTemplate, file handling, validatePersonal above this line) */

function prevStep(){}
function nextStep(){}

document.getElementById('stepBody').innerHTML = '<div style="padding:40px;text-align:center;color:var(--muted)">Loading…</div>';
```
with:
```html
const STEPS = [
  {id:1, title:'Personal Info', sub:'Basic & contact details'},
  {id:2, title:'Education', sub:'Academic qualifications'},
  {id:3, title:'Experience', sub:'Work history'},
  {id:4, title:'NOC', sub:'No objection certificate'},
  {id:5, title:'Licenses', sub:'Professional licenses'},
  {id:6, title:'Training/Certificates', sub:'Trainings & certifications'},
  {id:7, title:'MO/PG/Registrar/Clinical Fellow', sub:'Role-specific details'},
];

const state = {
  currentStep: 1,
  maxReached: 1,
  personal: {
    firstName:'', lastName:'', gender:'', fatherName:'', husbandName:'',
    dob:'', maritalStatus:'', cnic:'', cnicIssue:'', cnicExpiry:'',
    religion:'', country:'', city:'', email:'', cell:'', emergency:'',
    disability:'No', disabilityDetails:'', tempAddress:'', permAddress:'', objectives:'',
    files:{ profilePic:null, idFront:null, idBack:null }
  }
};

function validatePersonal(){ return {ok:true, missing:[]}; }

function renderStepper(){
  document.getElementById('stepper').innerHTML = `<div class="stepper-track">${STEPS.map(s=>{
    const done = s.id < state.maxReached;
    const current = s.id === state.currentStep;
    const clickable = s.id <= state.maxReached;
    const status = done ? 'COMPLETED' : (current ? 'CURRENT' : 'UPCOMING');
    return `<div class="step ${done?'done':''} ${current?'current':''} ${clickable?'clickable':'disabled'}" ${clickable?`onclick="goToStep(${s.id})"`:''}>
      <div class="step-circle">${done?'✓':String(s.id).padStart(2,'0')}</div>
      <div class="step-title">${s.title}</div>
      <div class="step-sub">${s.sub}</div>
      <div class="step-status">${status}</div>
    </div>`;
  }).join('')}</div>`;
}

function goToStep(id){
  if(id > state.maxReached) return;
  state.currentStep = id;
  renderStepper();
  renderStepBody();
  window.scrollTo({top:0, behavior:'smooth'});
}

function prevStep(){
  if(state.currentStep>1){ state.currentStep--; renderStepper(); renderStepBody(); window.scrollTo({top:0, behavior:'smooth'}); }
}

function nextStep(){
  document.getElementById('gateMsg').textContent = '';
  if(state.currentStep===1){
    const {ok, missing} = validatePersonal();
    if(!ok){ document.getElementById('gateMsg').textContent = `Please complete: ${missing[0]}${missing.length>1?` (+${missing.length-1} more)`:''}`; return; }
  }
  if(state.currentStep<7){
    state.currentStep++;
    state.maxReached = Math.max(state.maxReached, state.currentStep);
    renderStepper();
    renderStepBody();
    window.scrollTo({top:0, behavior:'smooth'});
  }
}

function placeholderTemplate(step){
  return `<div class="placeholder-card">
    <span class="material-symbols-outlined">hourglass_top</span>
    <div style="font-weight:800;font-size:15px;color:var(--ink)">${step.title}</div>
    <div style="font-size:13px;margin-top:6px">This step is coming soon.</div>
  </div>`;
}

function renderStepBody(){
  document.getElementById('btnBack').style.visibility = state.currentStep===1 ? 'hidden' : 'visible';
  document.getElementById('btnContinue').textContent = state.currentStep===7 ? 'Finish' : 'Continue →';
  const body = document.getElementById('stepBody');
  if(state.currentStep===1){ body.innerHTML = typeof personalInfoTemplate==='function' ? personalInfoTemplate() : '<div style="padding:40px;text-align:center;color:var(--muted)">Personal Info form coming in Task 3</div>'; }
  else { body.innerHTML = placeholderTemplate(STEPS[state.currentStep-1]); }
}

renderStepper();
renderStepBody();

/* FORM-JS-MARKER (Task 3 & 4 insert field helpers, personalInfoTemplate, file handling, validatePersonal above this line) */
```

- [ ] **Step 3: Manual verification**

Open `profile-builder.html` in a browser. Confirm:
- Stepper renders 7 connected circles: step 1 shown as "CURRENT" (blue ring), steps 2–7 shown as "UPCOMING" (grey, not clickable).
- Step body shows "Personal Info form coming in Task 3" placeholder text.
- Click "Continue →": step 2 becomes current, step 1 becomes "COMPLETED" (filled blue circle with ✓), step body now shows the "Education" placeholder card with an hourglass icon and "This step is coming soon."
- Click step 1's circle in the stepper: navigates back to step 1, "Back" button is hidden on step 1 and visible on step 2+.
- Click through to step 7: Continue button label changes to "Finish". Clicking it does nothing further (no step 8), no console errors.
- Try clicking step 5 or 6 directly in the stepper while only on step 2 (not yet reached): nothing happens (not clickable) — confirms `maxReached` gating works.

- [ ] **Step 4: Commit**

```bash
git add profile-builder.html
git commit -m "Add stepper component and step navigation logic"
```

---

### Task 3: Personal Info — identity fields, field helpers, file upload + lightbox

**Files:**
- Modify: `profile-builder.html` (insert at `FORM-CSS-MARKER`, `FILE-CSS-MARKER`, `FORM-JS-MARKER`; add lightbox markup to body)

**Interfaces:**
- Consumes: `state.personal` and `state.personal.files` (from Task 2), `renderStepBody()` (from Task 2, called after file upload / disability toggle to re-render).
- Produces: helper functions `fld(opts)`, `selectFld(opts)`, `fileFld(opts)`, `textareaFld(opts)` (used by Task 4 too), `updatePersonal(id, value)`, `onPersonalFile(event, id)`, `viewSaved(id)`, `closeLightbox(event)`, and `personalInfoTemplate()` (Task 3 builds the identity/contact fields into it; Task 4 appends the remaining fields to the same function body — see Task 4 Step 1, which replaces this function).

- [ ] **Step 1: Insert form field CSS at `FORM-CSS-MARKER`**

Replace:
```html
  /* FORM-CSS-MARKER (Task 3 inserts form field styles above this line) */
```
with:
```html
  .fld{margin-bottom:16px}
  .fld label{display:block;font-size:12.5px;font-weight:700;color:#334155;margin-bottom:7px}
  .fld .req{color:var(--red)}
  .lbl-ur{font-family:'Noto Nastaliq Urdu',serif;font-size:15px;font-weight:600;direction:rtl;unicode-bidi:isolate}
  .fld .inp{display:flex;align-items:center;border:1px solid var(--line);border-radius:10px;height:46px;padding:0 14px;background:#fff}
  .fld .inp .material-symbols-outlined{font-size:19px;color:var(--muted);margin-right:8px;flex:none}
  .fld .inp input,.fld .inp select{border:0;outline:0;flex:1;font-size:14px;background:transparent;color:var(--ink)}
  .fld .inp select{appearance:none}
  .fld .inp:focus-within{border-color:var(--brand)}
  .fld textarea{width:100%;border:1px solid var(--line);border-radius:10px;padding:12px 14px;font-size:14px;color:var(--ink);resize:vertical;min-height:90px;font-family:inherit}
  .fld textarea:focus{outline:0;border-color:var(--brand)}
  .frow2{display:grid;grid-template-columns:1fr 1fr;gap:16px}
  .field-err{font-size:11px;color:var(--red);margin-top:6px;font-weight:600}

  /* FORM-CSS-MARKER (Task 3 inserts form field styles above this line) */
```

- [ ] **Step 2: Insert file upload + lightbox CSS at `FILE-CSS-MARKER`**

Replace:
```html
  /* FILE-CSS-MARKER (Task 3 inserts file upload + lightbox styles above this line) */
```
with:
```html
  .drop{border:1.5px dashed #cbd5e1;border-radius:12px;padding:20px 14px;text-align:center;cursor:pointer;transition:.15s;background:#fafbfc}
  .drop:hover{border-color:var(--brand);background:var(--brand-soft)}
  .drop.filled{border-color:#86efac;background:var(--green-soft)}
  .drop .di{width:36px;height:36px;border-radius:10px;background:var(--brand-soft);color:var(--brand);display:grid;place-items:center;margin:0 auto 9px}
  .drop.filled .di{background:#dcfce7;color:var(--green)}
  .drop .dtxt{font-size:12.5px;font-weight:700}
  .drop.filled .dtxt{color:#166534}
  .drop-meta{font-size:11px;color:var(--muted);margin-top:8px}
  .view-link{display:flex;align-items:center;gap:4px;font-size:11.5px;font-weight:700;color:var(--brand);margin-top:8px;cursor:pointer;justify-content:center}
  .view-link .material-symbols-outlined{font-size:16px}

  .lightbox{position:fixed;inset:0;background:rgba(15,23,41,.75);display:none;align-items:center;justify-content:center;z-index:100;padding:20px}
  .lightbox.open{display:flex}
  .lightbox img{max-width:90vw;max-height:85vh;border-radius:12px;box-shadow:0 20px 60px rgba(0,0,0,.4)}
  .lightbox-close{position:absolute;top:20px;right:24px;color:#fff;font-size:28px;cursor:pointer}

  /* FILE-CSS-MARKER (Task 3 inserts file upload + lightbox styles above this line) */
```

- [ ] **Step 3: Add lightbox markup to the body**

Find, in `profile-builder.html`:
```html
  <div class="foot-space"></div>
</div>

<script>
```
Replace with:
```html
  <div class="foot-space"></div>
</div>

<div class="lightbox" id="lightbox" onclick="closeLightbox(event)">
  <span class="lightbox-close" onclick="closeLightbox(event)">&times;</span>
  <img id="lightboxImg" src="" alt="Preview">
</div>

<script>
```

- [ ] **Step 4: Insert field helpers + identity-section `personalInfoTemplate()` at `FORM-JS-MARKER`**

Replace:
```html
/* FORM-JS-MARKER (Task 3 & 4 insert field helpers, personalInfoTemplate, file handling, validatePersonal above this line) */
```
with:
```html
function fld(opts){
  const {label, ur, icon, id, type='text', required=false, value='', placeholder=''} = opts;
  return `<div class="fld">
    <label>${label} / <span class="lbl-ur">${ur}</span> ${required?'<span class="req">*</span>':''}</label>
    <div class="inp"><span class="material-symbols-outlined">${icon}</span><input type="${type}" id="${id}" value="${value}" placeholder="${placeholder}" oninput="updatePersonal('${id}', this.value)"></div>
  </div>`;
}

function selectFld(opts){
  const {label, ur, icon, id, options, required=false} = opts;
  return `<div class="fld">
    <label>${label} / <span class="lbl-ur">${ur}</span> ${required?'<span class="req">*</span>':''}</label>
    <div class="inp"><span class="material-symbols-outlined">${icon}</span>
      <select id="${id}" onchange="updatePersonal('${id}', this.value)">
        ${options.map(o=>`<option value="${o}" ${state.personal[id]===o?'selected':''}>${o||'Select...'}</option>`).join('')}
      </select>
    </div>
  </div>`;
}

function fileFld(opts){
  const {label, ur, icon, id, required=false} = opts;
  const f = state.personal.files[id];
  return `<div class="fld">
    <label>${label} / <span class="lbl-ur">${ur}</span> ${required?'<span class="req">*</span>':''}</label>
    <div class="drop ${f?'filled':''}" onclick="document.getElementById('file_${id}').click()">
      <div class="di"><span class="material-symbols-outlined">${icon||'description'}</span></div>
      <div class="dtxt">${f? '✓ '+f.name : 'No file chosen'}</div>
    </div>
    <div class="drop-meta">Max file size allowed: 300 KB</div>
    <div class="field-err" id="err_${id}"></div>
    <input type="file" id="file_${id}" accept="image/*" style="display:none" onchange="onPersonalFile(event,'${id}')">
    ${f?`<div class="view-link" onclick="viewSaved('${id}')"><span class="material-symbols-outlined">visibility</span> View Saved Image</div>`:''}
  </div>`;
}

function textareaFld(opts){
  const {label, ur, icon, id, required=false, placeholder=''} = opts;
  return `<div class="fld">
    <label>${label} / <span class="lbl-ur">${ur}</span> ${required?'<span class="req">*</span>':''}</label>
    <div style="display:flex;align-items:flex-start;gap:8px">
      <span class="material-symbols-outlined" style="color:var(--muted);margin-top:12px">${icon}</span>
      <textarea id="${id}" placeholder="${placeholder}" oninput="updatePersonal('${id}', this.value)">${state.personal[id]||''}</textarea>
    </div>
  </div>`;
}

function updatePersonal(id, value){
  state.personal[id] = value;
  if(id==='disability'){ renderStepBody(); }
}

function onPersonalFile(e, id){
  const file = e.target.files[0];
  const errEl = document.getElementById('err_'+id);
  errEl.textContent = '';
  if(!file) return;
  if(file.size > 300*1024){ errEl.textContent = 'File exceeds 300 KB limit.'; e.target.value=''; return; }
  if(!file.type.startsWith('image/')){ errEl.textContent = 'Please upload an image file.'; e.target.value=''; return; }
  const reader = new FileReader();
  reader.onload = ()=>{ state.personal.files[id] = {name:file.name, dataUrl:reader.result}; renderStepBody(); };
  reader.readAsDataURL(file);
}

function viewSaved(id){
  const f = state.personal.files[id];
  if(!f) return;
  document.getElementById('lightboxImg').src = f.dataUrl;
  document.getElementById('lightbox').classList.add('open');
}

function closeLightbox(e){
  if(e.target.id==='lightbox' || e.target.classList.contains('lightbox-close')){
    document.getElementById('lightbox').classList.remove('open');
  }
}

function personalInfoTemplate(){
  const p = state.personal;
  return `
    ${fileFld({label:'Profile Picture', ur:'پروفائل تصویر', icon:'add_a_photo', id:'profilePic', required:true})}
    <div class="frow2">
      ${fld({label:"First Name", ur:'پہلا نام', icon:'badge', id:'firstName', required:true, value:p.firstName})}
      ${fld({label:"Last Name", ur:'آخری نام', icon:'person', id:'lastName', required:true, value:p.lastName})}
    </div>
    <div class="frow2">
      ${selectFld({label:'Gender', ur:'جنس', icon:'wc', id:'gender', options:['','Male / مرد','Female / خاتون','Other / دیگر']})}
      ${fld({label:"Father's Name", ur:'والد کا نام', icon:'family_history', id:'fatherName', required:true, value:p.fatherName})}
    </div>
    <div class="frow2">
      ${fld({label:'Husband Name', ur:'خاوند کا نام', icon:'person_heart', id:'husbandName', value:p.husbandName, placeholder:'N/A'})}
      ${fld({label:'DOB', ur:'تاریخ پیدائیش', icon:'calendar_today', id:'dob', type:'date', required:true, value:p.dob})}
    </div>
    <div class="frow2">
      ${selectFld({label:'Marital Status', ur:'ازدواجی حیثیت', icon:'loyalty', id:'maritalStatus', options:['','Single / غیر شادی شدہ','Married / شادی شدہ','Divorced / طلاق یافتہ','Widowed / بیوہ']})}
      ${fld({label:'CNIC', ur:'شناختی کارڈ', icon:'id_card', id:'cnic', required:true, value:p.cnic, placeholder:'xxxxx-xxxxxxx-x'})}
    </div>
    <div class="frow2">
      ${fld({label:'CNIC Issue Date', ur:'تاریخ اجراء', icon:'calendar_month', id:'cnicIssue', type:'date', required:true, value:p.cnicIssue})}
      ${fld({label:'CNIC Expiry', ur:'تاریخ منسوخ', icon:'event_busy', id:'cnicExpiry', type:'date', required:true, value:p.cnicExpiry})}
    </div>
    <div class="frow2">
      ${fileFld({label:'ID Card (Front)', ur:'شناختی کارڈ (سامنے)', icon:'badge', id:'idFront', required:true})}
      ${fileFld({label:'ID Card (Back)', ur:'شناختی کارڈ (پیچھے)', icon:'badge', id:'idBack', required:true})}
    </div>
  `;
}

/* FORM-JS-MARKER (Task 3 & 4 insert field helpers, personalInfoTemplate, file handling, validatePersonal above this line) */
```

- [ ] **Step 5: Manual verification**

Open `profile-builder.html`. Confirm on step 1:
- Profile Picture, First Name, Last Name, Gender, Father's Name, Husband Name, DOB, Marital Status, CNIC, CNIC Issue Date, CNIC Expiry, ID Card (Front), ID Card (Back) fields all render with bilingual labels (Urdu text visible in Nastaliq style) and Material icons to the left of each input.
- Typing in "First Name" updates `state.personal.firstName` — verify via DevTools console: type in the field, then run `state.personal.firstName` in console and confirm it reflects the typed value.
- Click the Profile Picture dropzone, choose an image under 300KB: dropzone turns green/filled, shows the filename, and a "👁 View Saved Image" link appears below it.
- Click "View Saved Image": lightbox opens showing the uploaded image full-size. Click the "×" or outside the image: lightbox closes.
- Try uploading a file over 300KB (or a non-image file): inline red error text appears under the dropzone, dropzone stays empty.
- Selecting "Male / مرد" from the Gender dropdown persists the selection when navigating to step 2 and back to step 1 (state isn't lost since it's the same page session).

- [ ] **Step 6: Commit**

```bash
git add profile-builder.html
git commit -m "Add Personal Info identity fields, file upload, and image lightbox"
```

---

### Task 4: Personal Info — remaining fields + Continue validation gating

**Files:**
- Modify: `profile-builder.html` (replace `personalInfoTemplate()` from Task 3 to append remaining fields; replace stub `validatePersonal()` from Task 2)

**Interfaces:**
- Consumes: `fld`, `selectFld`, `textareaFld` helpers and `state.personal` (from Task 3), `renderStepBody()` / `nextStep()` (from Task 2).
- Produces: final `personalInfoTemplate()` (all 24 Personal Info fields) and final `validatePersonal()` — both fully replace the Task 2/3 stand-ins, no other task depends on further changes to these.

- [ ] **Step 1: Replace `personalInfoTemplate()` to append the remaining fields**

Find the closing of `personalInfoTemplate()` from Task 3:
```html
    <div class="frow2">
      ${fileFld({label:'ID Card (Front)', ur:'شناختی کارڈ (سامنے)', icon:'badge', id:'idFront', required:true})}
      ${fileFld({label:'ID Card (Back)', ur:'شناختی کارڈ (پیچھے)', icon:'badge', id:'idBack', required:true})}
    </div>
  `;
}
```
Replace with:
```html
    <div class="frow2">
      ${fileFld({label:'ID Card (Front)', ur:'شناختی کارڈ (سامنے)', icon:'badge', id:'idFront', required:true})}
      ${fileFld({label:'ID Card (Back)', ur:'شناختی کارڈ (پیچھے)', icon:'badge', id:'idBack', required:true})}
    </div>
    <div class="frow2">
      ${selectFld({label:'Religion', ur:'مزہب', icon:'auto_stories', id:'religion', options:['','Islam','Christianity','Hinduism','Other']})}
      ${selectFld({label:'Residing Country', ur:'موجودا رہائش ملک', icon:'public', id:'country', required:true, options:['','Pakistan','Other']})}
    </div>
    <div class="frow2">
      ${fld({label:'City', ur:'شہر', icon:'location_city', id:'city', value:p.city})}
      ${fld({label:'Email', ur:'ای میل', icon:'mail', id:'email', type:'email', required:true, value:p.email})}
    </div>
    <div class="frow2">
      ${fld({label:'Cell Phone', ur:'موبائل نمبر', icon:'call', id:'cell', type:'tel', required:true, value:p.cell})}
      ${fld({label:'Emergency Number', ur:'ہنگامی نمبر', icon:'emergency', id:'emergency', type:'tel', value:p.emergency})}
    </div>
    <div class="frow2">
      ${selectFld({label:'Disability', ur:'معذوری', icon:'accessible', id:'disability', options:['No','Yes']})}
      ${p.disability==='Yes' ? textareaFld({label:'Disability Details', ur:'معذوری کی تفصیل', icon:'medical_information', id:'disabilityDetails', placeholder:'Describe your disability'}) : '<div></div>'}
    </div>
    ${textareaFld({label:'Temporary Address', ur:'عارضی پتہ', icon:'home_pin', id:'tempAddress', required:true, placeholder:'Enter temporary address'})}
    ${textareaFld({label:'Permanent Address', ur:'مستقل پتہ', icon:'house', id:'permAddress', placeholder:'Enter permanent address'})}
    ${textareaFld({label:'Objectives/Summary', ur:'اپنے بارے میں خلاصہ', icon:'summarize', id:'objectives', placeholder:'Briefly summarize your objectives'})}
  `;
}
```

- [ ] **Step 2: Replace the stub `validatePersonal()` from Task 2 with real validation**

Find:
```html
function validatePersonal(){ return {ok:true, missing:[]}; }
```
Replace with:
```html
function validatePersonal(){
  const p = state.personal;
  const missing = [];
  if(!p.files.profilePic) missing.push('upload profile picture');
  if(!p.firstName) missing.push('enter first name');
  if(!p.lastName) missing.push('enter last name');
  if(!p.fatherName) missing.push("enter father's name");
  if(!p.dob) missing.push('enter date of birth');
  if(!p.cnic) missing.push('enter CNIC');
  if(!p.cnicIssue) missing.push('enter CNIC issue date');
  if(!p.cnicExpiry) missing.push('enter CNIC expiry date');
  if(!p.files.idFront) missing.push('upload ID card front');
  if(!p.files.idBack) missing.push('upload ID card back');
  if(!p.country) missing.push('select residing country');
  if(!p.email) missing.push('enter email');
  if(!p.cell) missing.push('enter cell phone');
  if(!p.tempAddress) missing.push('enter temporary address');
  return { ok: missing.length===0, missing };
}
```

- [ ] **Step 3: Manual verification**

Open `profile-builder.html`. Confirm:
- All 24 Personal Info fields render in order: Profile Picture, First/Last Name, Gender, Father's/Husband Name, DOB, Marital Status, CNIC + Issue/Expiry, ID Card Front/Back, Religion, Residing Country, City, Email, Cell Phone, Emergency Number, Disability, (Disability Details — hidden), Temporary Address, Permanent Address, Objectives/Summary.
- With all fields empty, click "Continue →": button does not advance, red message appears near the button reading "Please complete: upload profile picture (+13 more)".
- Set Disability to "Yes": a "Disability Details" textarea appears immediately below (bilingual label, `medical_information` icon). Set it back to "No": the textarea disappears.
- Fill in every required field (`*`) — Profile Picture, First Name, Last Name, Father's Name, DOB, CNIC, CNIC Issue Date, CNIC Expiry, ID Card Front, ID Card Back, Residing Country, Email, Cell Phone, Temporary Address. Click "Continue →": advances to step 2 ("Education" placeholder), step 1 now shows "COMPLETED" in the stepper.
- Navigate back to step 1 via the stepper: all previously entered values (text fields, selects, uploaded files with their preview links) are still shown, confirming `state.personal` persists across step navigation within the session.

- [ ] **Step 4: Commit**

```bash
git add profile-builder.html
git commit -m "Complete Personal Info fields and Continue validation gating"
```
