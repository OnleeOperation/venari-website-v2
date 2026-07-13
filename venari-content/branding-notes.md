# Branding Notes

## Logo

The Venari Asset Management logo is visible on their website and LinkedIn page but
could not be scraped directly (site returns 403). 

### How to retrieve the logo:
1. Visit https://venariam.com/ in a browser
2. Visit https://www.linkedin.com/company/venariassetmanagement (company logo visible
   in the header — right-click > Save image)
3. Check the page source at venariam.com for <img> src paths pointing to logo files

### Logo description (from LinkedIn profile thumbnail):
- Appears to be a stylized mark — likely a "V" shape or abstract geometric form
- Used as both a square icon (LinkedIn) and likely a horizontal lockup on the website
- Style: clean, modern, financial/institutional look

### Logo file to retrieve:
- Check: https://venariam.com/favicon.ico (site icon, small version)
- Check page source for paths like /images/logo.* or /assets/logo.*

---

## Color Palette

**Note:** Exact hex codes could not be extracted because the website blocks scraping.
The colors below are inferred from LinkedIn thumbnails and the professional financial
sector context. Must be verified by viewing the live site.

### Inferred / Observed Colors
| Role | Description | Notes |
|------|-------------|-------|
| Primary background | Very dark navy or black | Typical institutional dark-mode finance aesthetic |
| Primary text | White or off-white | Contrast against dark bg |
| Accent / CTA | Gold, amber, or electric blue | Common in premium finance brands |
| Secondary text | Light grey | For body copy |

### Brand Aesthetic
- Dark, premium, institutional
- Minimal design — lets numbers and content speak
- Modern/tech forward (supports the dark pool / ML signals narrative)
- Likely uses a sans-serif font (e.g. Inter, Neue Haas Grotesk, or similar)

---

## Typography (inferred)
- Headlines: Bold, large, modern sans-serif
- Body: Clean, readable sans-serif
- Likely one typeface family used throughout (common in financial brands)
- No decorative or serif fonts based on the modern tech-finance positioning

---

## Tone & Voice
- Confident and authoritative
- Data-driven, performance-focused
- Aspirational and accessible ("democratized")
- Uses financial terminology but aims to be approachable to retail investors
- Direct and concise

---

## Action Required
To get the exact brand colors and logo files, someone needs to:
1. Open https://venariam.com in a browser
2. Use browser DevTools (F12 > Elements or Sources) to find CSS color variables
3. Download the logo from LinkedIn or the website source
4. Save logo files (SVG preferred, PNG as backup) into this venari-content folder
