# Engineering project case studies

Omri Halfon | Software Engineering, Bar-Ilan University

[Portfolio and video demonstrations](https://portfolio.omrihalfon48.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/omri-halfon-140305356/) · [GitHub profile](https://github.com/omriHalfon)

| Project | Engineering focus | Evidence |
|---|---|---|
| [GripSensePro](#gripsensepro) | Embedded control and telemetry | Hackathon prototype and demos |
| [DriveStack](#drivestack) | Distributed storage and cross-platform clients | Collaborative public source |
| [Evenia / HatunApp](#evenia--hatunapp) | Event workflows and constraint-based seating | Public landing page; platform design |
| [Item12](#item12) | Document parsing and automation | Public Python prototype |

## GripSensePro

**First place — BIU Formula Student Hackathon.** Team-built embedded prototype for detecting simulated tire grip utilization and demonstrating an active rear wing. My work included bare-metal C firmware on the STM32.

```mermaid
flowchart LR
  J[Joystick: simulated acceleration] --> M[STM32 Nucleo-G491RE]
  M --> G[Friction-circle grip model]
  G --> B[Buzzer feedback]
  G --> S[Stepper motor and wing]
  M -->|UART telemetry| P[Python live dashboard]
```

**Technical decisions:** A friction-circle model combines lateral and longitudinal acceleration into a grip-utilization signal. The microcontroller uses this signal for audible feedback and an aerodynamic actuator demonstration. UART telemetry separates device control from Python visualization, allowing acceleration, utilization, wing angle and simulated deceleration to be observed together.

**Evidence:** [Watch the wing and dashboard demos](https://portfolio.omrihalfon48.chatgpt.site) · [Hackathon announcement](https://www.linkedin.com/posts/omri-halfon-140305356_hackathon-embeddedsystems-stm32-activity-7518348693410881536-sv7r).

**Scope:** This is a simulated-input prototype, not a validated automotive safety or aerodynamic system. Firmware source is not linked publicly here.

---

## DriveStack

Collaborative cloud-drive engineering project with a React web interface, mobile client, Node.js API and a C++ storage service.

```mermaid
flowchart LR
  W[React web client] --> A[Node.js / Express API]
  R[React Native mobile client] --> A
  A --> D[(MongoDB metadata)]
  A -->|TCP| C[C++17 storage server]
  C --> T[Thread pool and command parser]
  T --> F[(Persistent file storage)]
  L[CLI] --> C
```

**Implementation:** The C++ server uses a five-worker thread pool and line-delimited command handling. Storage commands include add, get, search and delete; the codebase also implements run-length encoding. The API and storage service are separate processes; Docker Compose coordinates the web client, API, database and storage service.

**Verification:** The upstream repository includes GoogleTest coverage for commands, parsing, compression and concurrency. To explore locally, review prerequisites and run the Compose configuration with `docker compose up -d --build`. This documentation describes the source configuration, not a new execution or benchmark.

[Source repository](https://github.com/yoavbenNun/DriveStack) · [Compose configuration](https://github.com/yoavbenNun/DriveStack/blob/main/docker-compose.yml) · [C++ server entry point](https://github.com/yoavbenNun/DriveStack/blob/main/ServerMain.cpp) · [Tests](https://github.com/yoavbenNun/DriveStack/tree/main/tests)

![DriveStack registration screen from the collaborative repository README](https://github.com/user-attachments/assets/6377624b-1e73-4b56-b224-b23c807cf655)

*Screenshot credited to the upstream DriveStack project README.*

---

## Evenia / HatunApp

Event-management platform in development, designed for couples and event organizers. The product brings guest lists, RSVP, seating, budgets and task management into one workflow.

```mermaid
flowchart LR
  U[Web / desktop interface] --> A[Node.js backend]
  A --> D[(Supabase PostgreSQL and Auth)]
  A --> S[Constraint-based seating engine]
  A --> Q[Outbound invitation queue]
  Q --> W[WhatsApp integration]
  W -->|RSVP events| A
```

**Design:** The seating component uses backtracking to consider social groups, locked tables and conflicts. The messaging design separates outbound invitations from RSVP state transitions and uses provider message identifiers for deduplication. The intended implementation uses vanilla JavaScript, Node.js, Supabase and an Electron desktop demo.

**Public evidence:** [Hebrew product website source](https://github.com/omriHalfon/HatunApp-Website) · [Portfolio](https://portfolio.omrihalfon48.chatgpt.site).

**Scope:** The diagram describes the platform design; the public repository contains a responsive landing page, not the application backend. WhatsApp activation is pending; no production delivery or seating-performance claim is made here.

---

## Item12

Python/Flask prototype that extracts the territory section (Item 12) of a Franchise Disclosure Document (FDD) from a text-based PDF.

```mermaid
flowchart LR
  U[PDF upload] --> F[Flask request handler]
  F --> P[pdfplumber: page text]
  P --> R[Regex: Item 12 to Item 13]
  R --> N[Normalize page labels and whitespace]
  N --> O[Extracted text in browser]
```

**Implementation:** The handler sanitizes the uploaded filename, writes the PDF to local storage, extracts page text, locates section boundaries with a case-insensitive regular expression and cleans the result before returning it. The public code accepts one PDF per request.

**Explore locally:**

```bash
git clone https://github.com/omriHalfon/item-12.git
cd item-12
python -m pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000` after starting the local development server.

**Limitations and next steps:** This prototype does not provide OCR for scanned documents or a batch-processing interface. Upload cleanup, output escaping, validation and automated tests should be added before deploying it or using sensitive documents. No throughput benchmark is claimed for the public source.

[Source repository](https://github.com/omriHalfon/item-12)

---

[Back to profile](https://github.com/omriHalfon) · [Explore the portfolio](https://portfolio.omrihalfon48.chatgpt.site)
