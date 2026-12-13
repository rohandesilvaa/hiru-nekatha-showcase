<p align="center">
  <img src="assets/logo.png" alt="Hiru Nekatha logo" width="96">
</p>

<h1 align="center">හිරු නැකත · Hiru Nekatha</h1>

<p align="center">
  <b>A Sinhala Vedic astrology platform: precise horoscopes from Swiss Ephemeris, explained by AI in Sinhala.</b><br>
  Horoscope charts · porondam matching · auspicious times (nekath) · AI readings · PDF reports
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Swiss_Ephemeris-6E4B1F" alt="Swiss Ephemeris">
  <img src="https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white" alt="Google Gemini">
  <img src="https://img.shields.io/badge/Language-සිංහල-E07A10" alt="Sinhala">
  <img src="https://img.shields.io/badge/Source-private-555" alt="Source code is private">
</p>

> **This is a showcase repository.** The source code is private. Every screenshot and the demo below come from the real app running locally, with a made-up birth profile.

<p align="center">
  <img src="assets/demo.gif" alt="Demo: the landing page, creating a horoscope, switching between chart, planets, strengths and dashas, then a porondam match" width="100%">
  <br>
  <sub>Creating a horoscope and running a porondam match. <a href="assets/demo.mp4">MP4 version</a>.</sub>
</p>

## What it does

Hiru Nekatha brings traditional Sri Lankan (Vedic) astrology online, fully in Sinhala. It calculates every chart with the same astronomical engine professional astrologers use, and then lets AI write a reading in plain Sinhala.

| Feature | What it gives you |
|---|---|
| **Horoscope (කේන්දරය)** | Rashi chart and navamsa (D9) in the Sri Lankan square style, with birth details, planetary positions, nakshatra and pada, houses |
| **Deep analysis** | Vimshottari dashas and antar dashas, Shadbala planetary strengths with a chart, aspects, yogas, Ashtakavarga, Jaimini, transits |
| **Porondam (පොරොන්දම්)** | Marriage compatibility for two charts: all porondam points, a score and a clear recommendation |
| **Nekath (නැකැත්)** | Auspicious times for events such as naming ceremonies, first rice feeding and more |
| **Thathkala chart** | A chart for the current moment |
| **AI readings** | Google Gemini writes a reading in Sinhala from the calculated chart; you can also ask a question (career, marriage …) |
| **Accounts & dashboard** | Sign-up, saved birth profiles, saved readings, usage limits per plan |
| **PDF export** | Printable A4 horoscope reports |

## How it works

<img src="assets/architecture.svg" alt="Architecture: Next.js app, FastAPI, astrology engine with Swiss Ephemeris, GeoNames, Google Gemini and the database" width="100%">

- **Astronomy first.** Planet positions come from **Swiss Ephemeris** (sidereal, Lahiri ayanamsa). The place of birth is turned into latitude, longitude and time zone with **GeoNames**.
- **Astrology rules in code.** Dashas, Shadbala, yogas, Ashtakavarga, porondam points and nekath are calculated in Python, with tests for the maths.
- **AI explains, it doesn't calculate.** Gemini gets the finished chart and writes the reading in Sinhala, so it never makes up planetary positions.
- **Accounts.** FastAPI with JWT cookies and bcrypt password hashes; SQLAlchemy models (users, birth profiles, predictions) with Alembic migrations, on SQLite or Postgres.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/landing.jpg" alt="Landing page in Sinhala"><br><sub>Landing page</sub></td>
    <td width="50%"><img src="assets/dashboard.jpg" alt="User dashboard with quick actions and plan usage"><br><sub>User dashboard</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/birth-chart.jpg" alt="Rashi chart and navamsa chart"><br><sub>Rashi chart and navamsa (D9)</sub></td>
    <td width="50%"><img src="assets/planets.jpg" alt="Planetary positions with nakshatra and pada"><br><sub>Planetary positions</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/shadbala.jpg" alt="Shadbala strength table and chart"><br><sub>Shadbala planetary strengths</sub></td>
    <td width="50%"><img src="assets/dashas.jpg" alt="Maha dasha and antar dasha periods"><br><sub>Dasha periods</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/yogas.jpg" alt="Yogas found in the chart"><br><sub>Yogas</sub></td>
    <td width="50%"><img src="assets/ashtakavarga.jpg" alt="Ashtakavarga table"><br><sub>Ashtakavarga</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/porondam-result.jpg" alt="Porondam result: 55 percent, recommended for marriage"><br><sub>Porondam result</sub></td>
    <td width="50%"><img src="assets/porondam-details.jpg" alt="Porondam point-by-point table"><br><sub>Porondam, point by point</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/ai-reading.jpg" alt="Asking a question for an AI reading"><br><sub>Asking for an AI reading</sub></td>
    <td width="50%" align="center"><img src="assets/mobile.jpg" alt="Landing page on a phone" width="240"><br><sub>On a phone</sub></td>
  </tr>
</table>

## Tech stack

| Area | Tools |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Zustand, Recharts |
| Backend | Python, FastAPI, SQLAlchemy 2, Alembic, SQLite / PostgreSQL, JWT, bcrypt |
| Astrology | pyswisseph (Swiss Ephemeris), Lahiri sidereal zodiac, GeoNames geocoding |
| AI | Google Gemini (`google-genai`) |

## About the source code

The code is kept private. I'm happy to walk through it, including the astrology calculations, in an interview. Reach me through my GitHub profile: [@rohandesilvaa](https://github.com/rohandesilvaa).
