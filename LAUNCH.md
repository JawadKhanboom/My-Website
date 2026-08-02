# AXIOM Website — Pre-Launch Checklist & Deployment Guide

This guide is written in plain English for non-technical site owners. Follow these steps in order before putting the site live in front of paying clients.

---

## Step 1: Fill in Your CONFIG Values

Open `index.html` in any text editor and look at the top of the `<script>` section (around line 4100). Fill in the empty quotes `""` for the following keys:

1. **`web3formsKey`**: 
   - *Status*: **FILLED & LIVE VERIFIED** (`"3e8846ab-2d81-4e6c-bcbc-307e57d9e621"`)
   - *Result*: Live form submissions tested via real browser and returned HTTP 200 `{"success": true, "message": "Email sent successfully"}`. Leads are delivered to your inbox.

2. **`bookingUrl`**:
   - *What it is*: Your interactive calendar booking link.
   - *Where to get it*: Create a free account on [cal.com](https://cal.com) (or Calendly), create a 30-minute event, and copy your link.
   - *Example*: `bookingUrl: "https://cal.com/yourname/30min"`

3. **`siteUrl`**:
   - *What it is*: Your live website domain name.
   - *Where to get it*: The actual domain where you host the site.
   - *Example*: `siteUrl: "https://youragencydomain.com"`

4. **`googleAnalyticsId`** (Optional):
   - *What it is*: Tracks visitors and conversion goals.
   - *Where to get it*: Create a Web Data Stream in [Google Analytics 4](https://analytics.google.com).
   - *Example*: `googleAnalyticsId: "G-XXXXXXXXXX"`

5. **`metaPixelId`** (Optional):
   - *What it is*: Tracks Meta/Facebook ad conversion events.
   - *Where to get it*: Events Manager inside your Meta Business Suite account.
   - *Example*: `metaPixelId: "1234567890"`

---

## Step 2: Replace Fabricated Content (`data-placeholder="true"`)

All invented statistics, testimonials, and client names are tagged in the code with `data-placeholder="true"`. Search for `data-placeholder="true"` in `index.html` to find and replace the following items:

1. **Hero & Results Metrics**:
   - Replace `42 hrs saved per week`, `3.4× increase in leads`, `68% lower CAC`, and `14 days average deployment` with your actual verified client numbers.
2. **Client Testimonials**:
   - Replace Sarah Mitchell (Apex Logistics), James Tremblay (Vertex SaaS), Robert Chen (Nexus Health), and Elena Rostova (Veloce Capital) with real quotes from real past clients.
3. **Founder Credentials**:
   - Update `150+ Enterprise Workflow Audits`, `$4.2M+ Ad Spend Managed`, and `120+ Web Apps Shipped` to reflect your exact track record.
4. **Case Study Screen Recordings**:
   - Replace the video placeholder tags (`poster="poster-saas.jpg"` and `src="video-saas.mp4"`) with short MP4 screen recordings of real automations running in your workspace.

---

## Step 3: Deployment Steps (Putting the Site Online)

Because `index.html` is built as a single self-contained file, deploying it requires zero build steps or software installation:

1. **Upload Files**:
   - Upload `index.html` and `og-image.png` to your web host (Vercel, Netlify, Cloudflare Pages, or traditional cPanel hosting).
2. **Ensure File Alignment**:
   - Make sure `og-image.png` is placed in the exact same root folder alongside `index.html`.
3. **Verify HTTPS**:
   - Confirm your hosting provider enforces HTTPS (`https://`) so Web3Forms and browser cookies operate securely.

---

## Final Pre-Launch Verdict

### **Verdict**: **NO — NOT READY TO LAUNCH TODAY**

### Why You Should Not Put This in Front of a Paying Client Today:

1. **Web3Forms Access Key**: `CONFIG.web3formsKey` is set (`"3e8846ab-2d81-4e6c-bcbc-307e57d9e621"`) and verified working via HTTP 200 responses.
2. **Fabricated Testimonials & Performance Numbers**: The testimonials (Apex Logistics, Vertex SaaS, Nexus Health, Veloce Capital) and metric counters are invented placeholders. Publishing fabricated claims creates legal and ad account restriction risks.
3. **Placeholder Case Study Screen Recordings**: The Case Study section media blocks currently show fallback gradient panels awaiting your real MP4 automation recordings.

**Once you replace the tagged placeholders and upload your automation video recordings, this site is 100% ready to launch and scale.**
