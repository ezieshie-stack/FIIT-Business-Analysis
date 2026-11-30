# FIIT Co. Website — Admin User Guide

A plain-English guide to managing every piece of content on the FIIT Co. customer-facing website. No coding required — everything in this guide is done through the management tool.

**Last updated:** April 22, 2026
**For questions:** contact David Ezieshi or the current development team.

---

## Table of Contents

1. [The big picture](#the-big-picture)
2. [Logging in](#logging-in)
3. [What you can edit](#what-you-can-edit)
4. [Common tasks — step-by-step](#common-tasks-step-by-step)
   - [Add a new trainer](#add-a-new-trainer)
   - [Write a new blog post](#write-a-new-blog-post)
   - [Update a class price](#update-a-class-price)
   - [Replace a hero image](#replace-a-hero-image)
   - [Add a promotional video](#add-a-promotional-video)
   - [Update studio hours](#update-studio-hours)
   - [Add a testimonial](#add-a-testimonial)
5. [Troubleshooting](#troubleshooting)
6. [What you CAN'T edit (yet)](#what-you-cant-edit-yet)

---

## The big picture

The FIIT Co. website lives at **fiitco.ca** (or the preview URL **fiit-website-liart.vercel.app** until the domain cutover is complete). Almost every piece of content you see on the public site can be edited through the management tool at **fiit-ops-kappa.vercel.app**.

**How it works:**
1. You log into the management tool.
2. You navigate to the "Website UI/UX" section in the sidebar.
3. You pick what you want to edit (Trainers, Blog, Pricing, etc.).
4. You save your change.
5. The public website updates **within about 1 second** — no developer needed.

---

## Logging in

1. Go to **https://fiit-ops-kappa.vercel.app**
2. Enter your admin email and password.
3. On the left sidebar, click the **▶ Website UI/UX** section to expand it. You'll see all 10 editable content types.

---

## What you can edit

Under **Website UI/UX**, there are 10 modules. Each handles a specific part of the website:

| Module | What it controls |
|---|---|
| **Trainers** | Coach bios, photos, and category (FIIT trainer vs Boxing Academy) — shown on homepage + About page |
| **Community** | Local business collaborator cards on /community page |
| **Class Formats** | The 12 class cards on /programs page |
| **Pricing** | All pricing plans (memberships, class packs, kids, small group, personal training, Boxing Academy) on /programs page |
| **Blog** | Journal posts at /blog (write full articles with a LinkedIn-style editor) |
| **Locations** | Studio address, phone, email, hours — shown in footer + /studio page |
| **Testimonials** | Member quotes in the homepage "Members Talk" section |
| **FAQ** | The Q&A section on the homepage |
| **Promo Videos** | YouTube video embeds placed anywhere across the site |
| **Images** | Hero backgrounds + studio gallery photos |

---

## Common tasks — step-by-step

### Add a new trainer

1. Sidebar → **Website UI/UX** → **Trainers**
2. Click **+ Add Trainer** (top right)
3. Fill in:
   - **Name** (required) — e.g. "Instructor B"
   - **Role** (required) — e.g. "Trainer · Kickboxing & Yoga"
   - **Category** — FIIT Trainer (for group classes) or Boxing Academy (for competition track)
   - **Short Bio** (required) — 1-2 lines, shown on hover card
   - **Full Bio** — multi-paragraph for the About page. Separate paragraphs with a blank line.
   - **Tags** — comma-separated, like "Boxing, Kickboxing, Founder"
   - **Display Order** — lower numbers show first (1 = first, 99 = last)
   - **Photo** — click Upload Photo → pick a headshot from your computer
4. Click **Add Trainer**
5. **Within 1 second:** the new trainer appears on both the homepage team section and the About page detailed bios.

**To reorder trainers:** click the ↑ / ↓ arrows next to each row on the list.

**To temporarily hide someone:** uncheck the "Active" checkbox next to their row. They disappear from the public website but their record stays in the database.

**To permanently delete:** click **Hide** (safer — makes them inactive).

---

### Write a new blog post

1. Sidebar → **Website UI/UX** → **Blog**
2. Click **+ New Post**
3. You're now in the editor. It looks like LinkedIn's article editor.
4. **Add a cover image:** click the big upload area at the top → pick an image from your computer.
5. **Type a title** in the large text field.
6. **Write your article** in the editor below. Use the toolbar:
   - **Paragraph / Heading** dropdown — for section headings
   - **B** / **I** — bold, italic
   - **Bulleted list** / **Numbered list**
   - **Quote** — for pull quotes
   - **Horizontal rule** — for visual breaks
   - **Link** — highlight text first, then click the link icon
   - **Image** — inserts an image inside the article body
7. Click **Save Draft** (bottom left of editor) to save WITHOUT publishing. Only visible to admins.
8. Click **Next →** when ready to publish. A form appears:
   - **Slug** — the URL, auto-generated from title (e.g. "new-years-wishes-from-jason"). Leave as-is unless you want a custom URL.
   - **Excerpt** — one paragraph shown on the blog listing page and in social previews.
   - **Category** — "Reflection", "Habits", "Nutrition", etc.
   - **Author** — defaults to your name
   - **Read time** — auto-estimated, leave blank to use the estimate
   - **Featured** — check this to pin as the hero post on /blog (only one at a time)
9. Click **Publish** when ready. The post appears on the public website within 60 seconds.

**To edit an existing post:** on the Blog list page, click **Edit** next to any post.

**To unpublish a post without deleting it:** edit → Next → Save as Draft (not Publish).

---

### Update a class price

1. Sidebar → **Website UI/UX** → **Pricing**
2. You'll see plans grouped by section (A · Memberships, A.2 · Class Packs, etc.)
3. Use the **Filter by section** dropdown to narrow down.
4. Find the plan you want to edit → click **Edit**
5. Update the **Price** field — e.g. change "$169.99" to "$179.99"
6. Optionally update the note, features, badge, etc.
7. Click **Save Changes**
8. The website updates within 1 second.

**To add a new pricing plan:**
1. Click **+ Add Plan** (top right)
2. Pick the section it belongs in
3. Choose "pricing card" (full with features) or "pack tile" (compact)
4. Fill in price, name, features, etc.
5. Save

**To edit section-level copy** (the big headline + description at the top of each section, like "Train The Way That Works For You."):
1. Edit any plan in that section
2. Open the **Section-level copy** panel at the bottom
3. Update the section label, title, or description
4. Save — changes apply to the whole section

---

### Replace a hero image

Hero images are the big pictures at the top of each page (Home, About, Programs, Blog).

1. Sidebar → **Website UI/UX** → **Images**
2. Find the hero slot you want to change (e.g. "Homepage Hero Background")
3. Click **Edit / Replace**
4. Click **Upload** → pick a new image (landscape orientation, at least 1600px wide for best quality)
5. Update the **Alt Text** — describe what's in the image. This is for screen readers and search engines.
6. Click **Save Changes**
7. The website updates within 1 second.

**To revert to the original image:** click **Hide** next to the slot. The website falls back to the original file stored on disk.

---

### Add a promotional video

1. Sidebar → **Website UI/UX** → **Promo Videos**
2. Click **+ Add Promo Video**
3. Fill in:
   - **Title** — internal label for your own reference (not shown on the site)
   - **YouTube URL** — paste any YouTube link. We extract the ID automatically. A thumbnail preview appears below.
   - **Page & Position** — pick where on the site the video appears. 22 positions available across 6 pages.
   - **Headline** — optional heading shown above the video
   - **Subheadline** — optional one-liner
   - **Display Order** — for when you have multiple videos in the same slot
4. Click **Add Promo Video**
5. Go to the page you picked → scroll to the position → the video plays automatically (muted) when scrolled into view.

**To move a video to a different position:** edit it, change the Page & Position dropdown, save.

**To temporarily hide a video:** uncheck Active.

---

### Update studio hours

1. Sidebar → **Website UI/UX** → **Locations**
2. Click **Edit** next to "FIIT Co. Leslieville"
3. Update the **Hours Mon–Fri** and **Hours Sat–Sun** fields. Free-text — e.g. "6:00 AM – 8:30 PM" or "Closed Christmas Day".
4. Click **Save Changes**
5. Hours update instantly in the footer AND on the /studio page.

**To update phone, email, or address:** same form.

**To add a second location** (when FIIT expands):
1. Click **+ Add Location**
2. Fill in the full form
3. Leave **Primary Location** UNCHECKED unless you want the new one to become the main address
4. Save

---

### Add a testimonial

1. Sidebar → **Website UI/UX** → **Testimonials**
2. Click **+ Add Testimonial**
3. Fill in:
   - **First Name** — e.g. "Instructor B"
   - **Last Initial** — e.g. "M"
   - **Role** — "Member", "Member · Parent", etc.
   - **Rating** — 1-5 stars
   - **Source** — "Google Review", "Direct"
   - **Quote** — the actual testimonial text
4. Save
5. The testimonial appears in the homepage "Members Talk" section.

---

## Troubleshooting

### "I updated something but the website still shows the old version"

Most changes appear within 1 second. Two exceptions:

- **Blog post changes** on the public `/blog` listing and detail pages may take up to 60 seconds due to caching. This is intentional — it keeps pages fast.
- **New blog post slugs** that didn't exist at build time may take slightly longer on their first visit, but load normally after that.

Try refreshing the page with Ctrl+Shift+R (hard refresh) to bypass the browser cache.

### "My photo didn't upload"

- Check the file size. Photos over 10MB sometimes fail.
- Try a smaller version (under 5MB is safe).
- Supported formats: JPG, PNG, WebP, GIF.
- If it keeps failing, check your internet connection.

### "I accidentally hid/deleted something"

- **If you clicked Hide:** just go back to the record and toggle **Active** back on. Nothing is lost.
- **If you clicked Delete on a blog post:** deleted permanently, cannot recover. For other modules, delete is also soft (hide). Only Blog's delete is permanent.

### "The admin tool is slow"

- Refresh the page
- Clear your browser cache
- Try a different browser (Chrome or Safari work best)
- If still slow, contact support — might be a Convex outage

### "I see 'Draft' next to a blog post but I want it published"

Click Edit → Next → Publish (not Save as Draft).

---

## What you CAN'T edit (yet)

Some parts of the website are still hardcoded. These require a developer to change:

- The Three Pillars section on the homepage (Fight Science / Built To Train / Zero Ego. All Heart.)
- The hero tagline "You're Worth The Fight"
- The strip/marquee text under the homepage hero ("Boxing · Strength · Conditioning...")
- The About page "Our Story" and "The Mantra" copy
- Nav menu items
- Footer legal links (Privacy Policy, Terms, Accessibility)
- Page layouts, fonts, colors

If any of these need to change, contact your developer.

---

## Quick Reference — URLs

| Purpose | URL |
|---|---|
| Public website (preview) | https://fiit-website-liart.vercel.app |
| Public website (live — when domain is cut over) | https://fiitco.ca |
| Admin tool | https://fiit-ops-kappa.vercel.app |
| Convex dashboard (database + files) | https://dashboard.convex.dev |

---

*Any feature that's editable here flows to the live website within 1 second. If something doesn't show up after a refresh, check the "Active" toggle and the published status (for blog posts).*

---

*Portfolio copy, shared with permission of FIIT Co.*
