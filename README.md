# RERUN — Reusable Food Delivery (Static Site)

This is a **single-file static website** for RERUN with:
- Story-driven landing page (heritage + sustainability, Telugu line)
- Impact & compliance sections (FSSAI, BIS, CPCB/EPR, DPDP)
- Support & Contact (email/phone/WhatsApp/Maps)
- Ticket centre for lost/broken dabba (generates Ticket ID)
- Vendor Login + **Dashboard** (inventory, transactions, CSV export)

> All functionality is client-side (no backend required). Forms can be connected to a free form service (see below).

---

## Quick Deploy (Choose one)

### Option A — Netlify (drag & drop — easiest)
1. Download this repo as a ZIP (or use the `index.html` you already have).
2. Go to **https://app.netlify.com/drop** and drag `index.html` onto the page.
3. Netlify will assign you a free URL like `https://your-site-name.netlify.app`.
4. In **Site settings → Domain management**, rename the site to something friendly (e.g., `rerun`).
5. Done. HTTPS is automatic.

### Option B — GitHub Pages (free)
1. Create a GitHub account (if needed) and a new repository named **`rerun-website`** (Public).
2. Upload **`index.html`** to the root of the repo and Commit.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Source: Deploy from a branch**.
5. Choose **Branch: `main`** and **Folder: `/ (root)`** → **Save**.
6. Wait ~1–2 minutes. Your site will appear at `https://<your-username>.github.io/rerun-website/`.

### Option C — Cloudflare Pages (free, Git-based)
1. Create a Cloudflare account → **Pages** → **Create a project** → **Upload assets** → **Direct upload**.
2. Drag the `index.html` file. (Or connect the GitHub repo and select it.)
3. Deploy. Cloudflare will provide a free URL.

---

## Connect the Forms (free, no backend)

You have two forms in the site:
- **Lead form** (Request our service)
- **Ticket form** (Report a lost/broken dabba)

### Option 1 — Formspree (simple, email-forwarding)
1. Create a free account at **https://formspree.io** → New Form → copy the endpoint, e.g. `https://formspree.io/f/abcdwxyz`.
2. Edit `index.html` and update each form:
   - Give the `<form>` an `action` and `method`:
     ```html
     <form id="lead-form" action="https://formspree.io/f/abcdwxyz" method="POST">
     ```
   - Remove or comment out the JS line that calls `e.preventDefault()` for that form, **or** keep it and use AJAX:

     **AJAX version (stays on the same page with a success message):**
     ```html
     <script>
       const lead = document.getElementById('lead-form');
       lead.addEventListener('submit', async (e)=>{
         e.preventDefault();
         const fd = new FormData(lead);
         const r = await fetch('https://formspree.io/f/abcdwxyz', {method:'POST', body: fd, headers:{'Accept':'application/json'}});
         if(r.ok){ document.getElementById('lead-success').style.display='inline-block'; lead.reset(); }
         else{ alert('Submission failed. Please try again.'); }
       });
     </script>
     ```

   - Repeat the same for the **ticket** form using a second Formspree endpoint.

3. In Formspree, set the destination email to **`rerunthecompany@gmail.com`**.

### Option 2 — Netlify Forms (if you deploy on Netlify)
1. Add the attribute `data-netlify="true"` to each form tag and add a hidden input with the form name:
   ```html
   <form name="lead" data-netlify="true">
     <input type="hidden" name="form-name" value="lead">
     ...
   </form>
   ```
2. Redeploy to Netlify. Submissions appear in **Forms** in your Netlify dashboard. You can set email notifications there.

> Tip: Keep the existing “mailto” and “tel” links as fallbacks.

---

## Editing Contents
- Update leadership, institute, and contact details directly in `index.html` (search for these strings).
- Replace Unsplash placeholder images with your brand assets (update the `<img src="...">` URLs).

---

## Notes on Privacy & Compliance
- Vendor login is **demo only**. Replace with real authentication (JWT + httpOnly cookie) when you add a backend.
- If you start collecting personal data (names, emails, phone numbers), add a **Privacy Policy** and retention period (DPDP-aligned).

---

## Local Preview
Just double‑click `index.html` to open in your browser. No build tools required.
