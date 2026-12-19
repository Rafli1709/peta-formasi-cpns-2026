# Peta Formasi CPNS 2026

An unofficial one-page website about Indonesia's 2026 civil servant selection (Seleksi CASN Nasional 2026, CPNS). It uses public data from the SSCASN portal and from official announcements, and helps a job seeker find the positions (formasi) that fit them, compare salaries and competition, and see the schedule and rules in one place.

*Situs tidak resmi, memakai data publik SSCASN (data portal per 13 Desember 2026, jumlah formasi dicek ulang 19 Desember 2026; pelamar BKN per 18 Desember 2026).*

The site is in Indonesian. It is not affiliated with BKN, KemenPANRB or any agency. Always check the official portal, [sscasn.bkn.go.id](https://sscasn.bkn.go.id), before you apply.

## What is on the page

| Section | What it shows |
|---|---|
| **Status bar** | whether registration is open and the countdown to the deadline (21 December 2026, 23.59 WIB) |
| **Cari formasi** | search the positions by keyword (job, unit, city) and by your study program; filter by agency, education level, job group, your age and minimum salary; sort by need, salary, age limit or competition; download the result as CSV; open a position's details |
| **Pilihan (☆)** | positions you starred, kept in your own browser, with a button to copy the list |
| **Gaji** | salary spread, salary per agency, per education level, and the highest-paid positions |
| **Pelamar** | applicants and submitted applications per agency, and the kind of field test (SKB) each agency uses |
| **Pembanding 2024** | the 2024 selection for comparison: how many passed each stage, SKD pass marks 2024 vs 2026, applicants per position, and a checker for your own SKD score (TWK, TIU, TKP) against the pass marks |
| **Instansi** | the agencies in the 2026 list and the official numbers per field |
| **Jadwal** | the selection timeline and when each agency opens |
| **Aturan** | general requirements, special categories (cum laude, disability, Papua, diaspora, athletes), SKD and SKB, documents, legal basis |
| **Cara daftar** | step by step registration on SSCASN |
| **Tanya jawab** | frequently asked questions, each linked to its source |
| **Sumber** | every source with its link and the date it was read, where sources disagree, and the method and limits |

The page has light, dark and automatic themes. The theme and your starred positions are saved in your browser's local storage only; nothing is sent anywhere.

## How it is built

Everything is in **one file, `index.html`**: the layout, the styles, the script and the data. The data (the snapshot of the SSCASN formation list, salaries, applicants, agencies, schedule and the 2024 comparison) is built into the page as `window.__DATA__`. There is no framework, no build step and no server code. The only things loaded from the internet are two Google Fonts; without them the page falls back to system fonts.

If the built-in data is missing, the script tries to load a `data.json` file next to the page instead. This repository does not include such a file or the scripts that collected the data, so updating the numbers means editing the data inside `index.html`.

## Run it on your own computer

You need nothing but a web browser.

1. Download the code:
   ```bash
   git clone https://github.com/Rafli1709/peta-formasi-cpns-2026.git
   ```
   Or press **Code → Download ZIP** on GitHub and unzip it. If you forked it, use your fork's address.
2. Open `index.html` in your browser (double-click it).

The file is about 6 MB, so the first load can take a moment.

If your browser blocks something when the page is opened as a file, serve the folder instead, for example with Python:

```bash
cd peta-formasi-cpns-2026
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Put your copy online

Because it is a single static file, any static host works. With **GitHub Pages**: fork the repository, open **Settings → Pages**, choose **Deploy from a branch**, pick `main` and the root folder, and save. After a minute the site is at `https://<your-username>.github.io/peta-formasi-cpns-2026/`.

If you publish a copy, keep the "unofficial" notice and the sources, and remember that the data is a snapshot from early December 2026: numbers on the official portal change.

## Good to know

- Salaries are the ranges the agencies published. You can choose whether the page counts the lower limit, the upper limit or the middle.
- Applicant numbers come from BKN's public updates and news reports, so they can differ from the portal. The **Sumber** section lists where sources disagree.
- The SKD checker only compares your scores with the published pass marks. It does not predict a result.
