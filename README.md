# 🎵 Music Streaming Charts: Power BI Dashboard

An interactive Power BI report on **2,568 charting tracks by 1,664 artists**, from Deezer genre charts and iTunes stores (snapshot: 1 December 2026). It answers four questions:

1. **What is on the charts, and which genres are most popular?**
2. **Who is behind the hits?**
3. **How do the hits sound?** (tempo, loudness, length, explicit lyrics)
4. **Which hits cross borders?**

![Charts](screenshots/01_charts.png)

---

## 📊 Report pages

| Page | What it shows |
|---|---|
| **Charts** | KPI tiles with decade bars, a vinyl "record card" for the top track in the selection, popularity by genre, tracks by release period, top tracks |
| **Artists** | Artist league table; click an artist to load their profile card and track list |
| **Sound** | Loudness vs popularity by genre, tempo bands, loudness by release period, explicit lyrics by genre |
| **Global** | Charting tracks per iTunes store, crossover rate by genre, and a 12-country strip showing where each hit charts |

| | |
|---|---|
| ![Artists](screenshots/02_artists.png) | ![Sound](screenshots/03_sound.png) |
| ![Global](screenshots/04_global.png) | |

---

## 💡 Key insights

- **Pop is the most popular genre.** It averages **74.1 out of 100**, ahead of **Metal (65.4)** and **Alternative (65.0)**. The average across all tracks is 44.3.
- **Newer releases are louder.** Average loudness rises from **-14.0 dB** for pre-1980 releases to **-8.9 dB** for 2025.
- **Few hits cross over.** Only **90 tracks (3.5%)** also chart on iTunes. Pop crosses over most often (**22.7%** of its tracks), followed by Country (11.5%).
- **Christmas travels furthest.** *All I Want for Christmas Is You* charts in **10 of 12** iTunes stores, the widest reach in the data.
- **Most artists appear once.** **73%** have a single track on the charts. Bing Crosby has the most, with 18.
- **Explicit lyrics are concentrated in a few genres:** **Rap/Hip Hop (52%)** and **Reggaeton (46%)**, against 10.5% overall.

### Reading the data correctly

- The file holds roughly the **top 100 tracks for each of 27 genres**, so track counts per genre say nothing about popularity. The report compares genres by **average score** (Deezer rank rescaled to 0–100).
- **BPM is available for only 33% of tracks.** The Sound page says so, and shows coverage as a KPI.
- It is a **single-day snapshot in December**, so there is no trend over time and seasonal songs are prominent.

---

## 🧱 Data model

```
┌──────────────────┐  *:1   ┌──────────────────────┐
│ Track Countries  ├───────►│        Tracks        │
│ track × store    │ (both) │ one row per track    │
└──────────────────┘        └──────────────────────┘
      219 rows                     2,568 rows

 _Measures (35 DAX measures)      KPI Tiles (config table for SVG cards)
```

- The `itunes_countries` text list (`"AU; CA; US"`) is split into a **bridge table** in Power Query, so a country can filter tracks.
- **CsvPath** Power Query parameter: change one value to repoint the source.
- Raw numeric columns are hidden and implicit measures are disabled. Every number comes from a measure.

---

## 🧮 DAX highlights

| Folder | Examples |
|---|---|
| Popularity | Avg Score, Mega-Hits, New Releases %, Best Position |
| Artists | Top Artist (`TOPN` with tie-break), Best Artist (3+ tracks), One-Track Artists % |
| Sound | Avg BPM, BPM Coverage %, Avg Loudness, Explicit % |
| iTunes | Crossover %, Avg Stores per Hit, Top Store, Widest Hit |
| Formatting | Genre Colour (highlights the top three with `RANKX`) |
| SVG Visuals | KPI Tile, Now Playing, Artist Spotlight, Score Bar, Store Strip |

**SVG visuals generated in DAX.** The KPI tiles, record card, artist profile, score bars and country strips are not custom visuals. They are measures that build SVG images (`dataCategory = ImageUrl`). One reusable `KPI Tile` measure drives all 20 tiles from a small config table.

The country strip, which lights up each store where a track charts:

```dax
VAR _cells =
    CONCATENATEX(
        _codes,
        VAR _on = CONTAINSSTRING(_list, [Value2])
        RETURN
            "<rect x='" & [Value1] * 24 & "' y='1' width='22' height='16' rx='3' fill='"
                & IF(_on, "#2CC5B0", "#1E2430") & "'/>" & ...,
        "",
        [Value1], ASC
    )
```

---

## 🎨 Design

- **Vinyl-record theme:** charcoal canvas with amber, teal and pink accents.
- **Designed canvas:** each page has an SVG background with an icon sidebar, header and panel frames. Visuals sit transparently on top.
- **Colour means something:** the top three genres are highlighted and the rest stay grey.
- Custom JSON theme and icon-based page navigation.

---

## 🛠 Built with

- **Power BI Desktop**, saved as a **PBIP project** (TMDL semantic model + PBIR report), so every measure, table and visual is readable plain text and works with Git.
- Power Query (M), DAX, SVG, JSON theme

---

## 📁 Dataset

**[Music Streaming Hits & Audio Charts (2026)](https://www.kaggle.com/datasets/khairan7/music-streaming-hits-charts-2026)** by Khairan Noor Fadhlillah on Kaggle, collected from the Deezer public API and Apple's iTunes Top 100 RSS feeds.
2,568 tracks · 22 columns · snapshot 1 December 2026 · licence **CC0 1.0 (public domain)**.

The data file (`music_streaming_hits_charts_2026.csv`) is not included in this repo. The Kaggle dataset is updated monthly, so a newer download may give different numbers.

---

## ▶️ How to open

1. Clone the repo and download the CSV from [Kaggle](https://www.kaggle.com/datasets/khairan7/music-streaming-hits-charts-2026).
2. Open `MusicCharts.pbip` in Power BI Desktop (latest version).
3. *Transform data → Manage parameters → `CsvPath`*: point it to your CSV, then **Refresh**.
