<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Ahmad Kaleem Bhatti" src="assets/banner-dark.svg" width="100%">
  </picture>
</p>

# Ahmad Kaleem Bhatti

I am a backend engineer in Islamabad, Pakistan. I build websites in React, phone apps in Flutter, a Windows app in Rust, and the servers behind them in Go, Python and TypeScript. The server is the part I like most.

I founded [Qualix](https://www.qualixofficial.com), finished two internships in 2026 and led the team of three behind [Fixious](https://fixious.qualixofficial.com). I study Computer Science at Air University and graduate in 2028.

<p align="center">
  <a href="mailto:ahmadkaleeem1@gmail.com"><img src="assets/link-email.svg" alt="Email"></a>
  &nbsp;
  <a href="https://linkedin.com/in/ahmadkaleembhatti"><img src="assets/link-linkedin.svg" alt="LinkedIn"></a>
  &nbsp;
  <a href="https://www.ahmadkaleem.tech"><img src="assets/link-portfolio.svg" alt="Portfolio"></a>
  &nbsp;
  <a href="https://www.ahmadkaleem.tech/Ahmad_Kaleem_Resume.pdf"><img src="assets/link-resume.svg" alt="Resume"></a>
  &nbsp;
  <a href="https://github.com/AhmaadKaleeem"><img src="assets/link-github.svg" alt="GitHub"></a>
</p>

<img src="assets/divider.svg" width="100%" alt="">

## What I work with

<table width="100%"><tr>
<td width="50%" valign="top">

**Backend systems**<br>
APIs, background jobs, access by role, rate limits and requests that are safe to repeat.

`TypeScript` `NestJS` `Node.js` `Express` `Go` `Python` `FastAPI` `PostgreSQL` `Redis` `Celery`

</td>
<td width="50%" valign="top">

**Web & desktop apps**<br>
Staff portals, product sites, Chrome extensions and a Windows desktop app.

`TypeScript` `JavaScript` `React` `Next.js` `Tailwind CSS` `Tauri` `Rust`

</td>
</tr><tr>
<td width="50%" valign="top">

**AI applications**<br>
Chatbots that search real answers first, call tools and can use models from several providers.

`RAG` `Semantic search` `BM25` `OpenAI embeddings` `LangChain` `OpenRouter` `NVIDIA NIM`

</td>
<td width="50%" valign="top">

**Cloud & delivery**<br>
Live deployments with tests on every pull request, secrets in Parameter Store, and no long-lived AWS keys.

`AWS EC2` `Vercel` `Supabase` `Docker` `GitHub Actions` `Railway`

</td>
</tr><tr>
<td width="50%" valign="top">

**Security engineering**<br>
A role check on every request, access that can be removed at once, and private fields that never reach a public page.

`JWT` `RLS`

</td>
<td width="50%" valign="top">

**Mobile & offline-first**<br>
Flutter apps that save work on the phone when there is no internet and upload it later.

`Flutter` `Dart` `SharedPreferences` `Riverpod`

</td>
</tr></table>

<img src="assets/divider.svg" width="100%" alt="">

## Projects

### Fixious

<img src="assets/badge-shipped.svg" alt="Shipped" height="16"> &ensp; [Live site](https://fixious.qualixofficial.com) &ensp; [How it works](https://www.ahmadkaleem.tech/case/fixious)

**A website where residents of Islamabad and Rawalpindi report a broken streetlight and follow the repair.**

I led the team of three that built it as a university project and put it live in 13 working days. I wrote most of the report pages, the map layer that groups nearby reports, search, notifications, the AI suggestions and private reports. I also deployed it on AWS and Vercel.

<details>
<summary>Engineering details</summary>

**Status changes.** Each one runs in a single PostgreSQL transaction that locks the report, saves its history and writes an audit entry. A late update gets a 409 and nothing is overwritten.

**Privacy.** The API checks every permission. Public pages return only approved fields and never include the reporter.

**Notifications.** They are saved with the change that caused them, and a background worker sends them later. In a local test with 3 forced stops, all 180 emails arrived and one arrived twice.

**Search.** In a local load test with 100,000 made-up reports and 5 people searching at once, trigram indexes cut the median search from about 1 s to 0.2 s.

**Stack.** NestJS, TypeORM and Supabase PostgreSQL on AWS EC2. React on Vercel.

</details>

### Qualix

<img src="assets/badge-shipped.svg" alt="Shipped" height="16"> &ensp; [Live site](https://www.qualixofficial.com) &ensp; [How it works](https://www.ahmadkaleem.tech/case/qualix)

**My startup. It replies to customers on WhatsApp and Instagram, then shows the team who is ready to buy.**

I wrote all of it, from the website in Next.js and the staff portal in React to the server in Python and FastAPI. It replies in English and Roman Urdu, gives each conversation a score from 0 to 10 and calls a person when the chat needs one.

<details>
<summary>Engineering details</summary>

**Lead score.** A model reads the conversation for five buying signals. They are the problem, the urgency, what the buyer already tried, the budget and whether they agreed to a call.

**Semantic search.** The support chatbot ranks FAQ answers by keyword with BM25 and by meaning with OpenAI embeddings, then merges the two lists with Reciprocal Rank Fusion. A question can find its answer even when the wording is different.

**Reply cache.** The first message of a conversation is compared with earlier ones. At 92% similarity or higher, Qualix reuses the saved reply from Redis and skips the model call.

**Stack.** FastAPI, PostgreSQL, Redis and Celery. React and Next.js.

</details>

### Messy Bun

<img src="assets/badge-shipped.svg" alt="Shipped" height="16"> &ensp; [Windows beta](https://github.com/AhmaadKaleeem/messy-bun-account-switcher) &ensp; [How it works](https://www.ahmadkaleem.tech/case/messy-bun)

**A Windows app that moves a chat from Claude Code to Codex, so you do not explain the task again.**

I built the Rust core, the Tauri desktop app and the TypeScript interface. Work and personal accounts stay apart, and each keeps its own sign-in. The app saves your folder before an agent edits it, so you can undo one file and keep the rest.

The first repo got 421 clones from 106 unique cloners in its first eight days on GitHub (14 to 21 December 2026).

### Kaar-e-Kamal

Internship, July to October 2026 &ensp; [How it works](https://www.ahmadkaleem.tech/case/kaar-e-kamal)

**A phone app for a welfare foundation. It takes a family's request from the form to the home visit to the decision.**

I built the first version alone in about a week, then led a team of three. The app is in Flutter and the API is in Go. Applicants, field workers, operations staff and admins each get their own portal.

<details>
<summary>Engineering details</summary>

**No signal.** A field worker records a visit offline. The app keeps it on the phone, and the worker uploads it later with a button.

**Sent twice, saved once.** Each submission carries a fingerprint, so a retry does not create a second case. In a local load test, 100 applicants sent the same form 5 times to 2 servers, and that made exactly 100 cases.

**Decisions.** A scoring engine checks each application against criteria that admins can change.

**Access.** The API checks the role of the user on every request, so access can be removed at once.

</details>

### Demetronics

Internship, August to September 2026 &ensp; [How it works](https://www.ahmadkaleem.tech/case/demetronics)

**Phones and a web portal that control water tanks and motors, with one server that checks every command.**

Phones used to write motor commands straight to the database. I put one Express API between the phones and the devices, built the React admin portal and moved the Flutter app to the new API. The work was in testing before its production release when I handed it over.

<details>
<summary>Engineering details</summary>

**Permission.** The API checks the role of the user and the owner of the device before it sends a command.

**Repeats.** In a local load test I repeated 250 commands 5,000 times, and the API sent each one once.

**Offline.** When the cloud is unreachable, the app talks to the device over the local network and queues the record for later.

</details>

### QEC Auto-Filler

<img src="assets/badge-shipped.svg" alt="Shipped" height="16"> &ensp; [How it works](https://www.ahmadkaleem.tech/case/qec-auto-filler)

**A Chrome extension that fills Air University's course evaluation forms.**

More than 1,000 students used it. The average time for the forms went from about 20 minutes to about 3. It is plain JavaScript and works through every open form by itself.

### PakLand

Semester project &ensp; [How it works](https://www.ahmadkaleem.tech/case/pakland)

**A property app where old listings expire and sellers earn a trust score.**

Two of us built it with Flutter and Firebase. A listing expires after 30 days unless the seller confirms it again. A model screens the text of each listing and sends the risky ones to a person.

### GradePilot

<img src="assets/badge-shipped.svg" alt="Shipped" height="16"> &ensp; [How it works](https://www.ahmadkaleem.tech/case/gradepilot)

**A Chrome extension that works out CGPA by Air University's retake rules and shows what a retake would change.**

It is plain JavaScript on Manifest V3. One part reads the page, one does the maths and one draws the window.

[See all 11 projects](https://www.ahmadkaleem.tech/myworks)

<img src="assets/divider.svg" width="100%" alt="">

## Open source

**[Google Timeline Visualizer](https://github.com/mahlernim/google-timeline-visualizer)** is an Android app with more than 3,000 stars.

- [#132](https://github.com/mahlernim/google-timeline-visualizer/pull/132) closes the export notification once the user has seen it in the app.
- [#146](https://github.com/mahlernim/google-timeline-visualizer/pull/146) saves the title inside the exported MP4 file.
- [#195](https://github.com/mahlernim/google-timeline-visualizer/pull/195) by the maintainer uses the caching approach from my prototype in [#176](https://github.com/mahlernim/google-timeline-visualizer/pull/176) and credits me as co-author.

## Quick answers

**What does Ahmad Kaleem Bhatti do?** Ahmad is a backend engineer who also builds the screens, on the web, on phones and on Windows.

**Does Ahmad do full stack work?** Yes. Both of his internships were full stack roles, and he builds websites in React and phone apps in Flutter along with the servers behind them.

**Is Ahmad open to work?** Yes, for a software engineering role, remote or on-site, with relocation if needed. The [resume](https://www.ahmadkaleem.tech/Ahmad_Kaleem_Resume.pdf) is one page.

**How can I reach Ahmad?** Write to [ahmadkaleeem1@gmail.com](mailto:ahmadkaleeem1@gmail.com) or send a message on [LinkedIn](https://linkedin.com/in/ahmadkaleembhatti).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./streak-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./streak-light.svg">
    <img alt="GitHub Streak" src="./streak-dark.svg">
  </picture>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)"  srcset="https://raw.githubusercontent.com/AhmaadKaleeem/AhmaadKaleeem/output/snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AhmaadKaleeem/AhmaadKaleeem/output/snake-light.svg">
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/AhmaadKaleeem/AhmaadKaleeem/output/snake-dark.svg" width="100%">
</picture>

<br>
<img src="assets/divider.svg" width="100%" alt="">
<br>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AhmaadKaleeem/AhmaadKaleeem/main/profile-3d-contrib/profile-night-green.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AhmaadKaleeem/AhmaadKaleeem/main/profile-3d-contrib/profile-green-animate.svg">
  <img alt="GitHub 3D Contribution Calendar" src="https://raw.githubusercontent.com/AhmaadKaleeem/AhmaadKaleeem/main/profile-3d-contrib/profile-night-green.svg" width="100%">
</picture>

<br>

<p align="center">
  <a href="mailto:ahmadkaleeem1@gmail.com"><img src="assets/link-email.svg" alt="Email"></a>
  &nbsp;
  <a href="https://linkedin.com/in/ahmadkaleembhatti"><img src="assets/link-linkedin.svg" alt="LinkedIn"></a>
  &nbsp;
  <a href="https://www.ahmadkaleem.tech"><img src="assets/link-portfolio.svg" alt="Portfolio"></a>
  &nbsp;
  <a href="https://www.ahmadkaleem.tech/Ahmad_Kaleem_Resume.pdf"><img src="assets/link-resume.svg" alt="Resume"></a>
</p>

<div align="center">
  <b>Ahmad Kaleem Bhatti</b> • Backend Engineer • Islamabad, Pakistan<br>
  <a href="https://www.ahmadkaleem.tech/">ahmadkaleem.tech</a> • <a href="https://www.linkedin.com/in/ahmadkaleembhatti/">LinkedIn</a>
</div>
