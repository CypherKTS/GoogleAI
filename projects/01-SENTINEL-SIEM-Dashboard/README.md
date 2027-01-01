# SENTINEL — Security Intelligence & Network Monitoring Dashboard

**An AI-assisted cybersecurity analytics application built around synthetic enterprise security event data.**

SENTINEL is an interactive, simulated Security Information and Event Management (SIEM) dashboard designed to visualize, explore, and analyze cybersecurity and network activity.

The project combines synthetic cybersecurity data generation with AI-assisted application development to create a multi-section dashboard for security event monitoring, network analysis, authentication review, and incident exploration.

> **Project classification:** Educational / Portfolio Project  
> **Environment:** Simulated cybersecurity data — not connected to a live enterprise network.

---

## Dashboard Preview

![SENTINEL Dashboard Overview](screenshots/01-overview.png)

## Dashboard Features

SENTINEL contains six primary dashboard sections:

### 01. Security Overview

![Security Overview](screenshots/01-overview.png)

Provides a high-level view of the simulated security environment, including event metrics, alert information, severity distribution, and activity trends.

### 02. Network Activity

![Network Activity](screenshots/02-network-activity.png)

Explores network traffic and communication patterns through protocol distribution, destination ports, originating IP addresses, and traffic volume.

### 03. Authentication

![Authentication](screenshots/03-authentication.png)

Provides visibility into authentication activity, including successful and failed login attempts, suspicious access patterns, and account-related events.

### 04. Threat Intelligence

![Threat Intelligence](screenshots/04-threat-intelligence.png)

Presents security alert information, MITRE ATT&CK tactic classifications, detection activity, and alert lifecycle information.

### 05. Event Explorer

![Event Explorer](screenshots/05-event-explorer.png)

Provides an interface for searching, filtering, sorting, and inspecting individual security event records.

### 06. Data Management

![Data Management](screenshots/06-data-management.png)

Supports CSV dataset uploads, data validation, dataset management, and exporting filtered event records.

---

## Dataset & Data Transformation

The project originated from an existing sales transaction CSV that was used as a structural reference for generating an entirely synthetic cybersecurity dataset.

Using Gemini Pro, the original business dataset was adapted into structured security event records representing activity within a fictional enterprise network.

The resulting dataset includes fields covering:

- Event identification and timestamps
- Source and destination IP addresses
- Network protocols and service ports
- Usernames, hostnames, and device types
- Network direction and security zones
- Event categories and enforcement actions
- Severity classifications and alert statuses
- Detection sources and MITRE ATT&CK tactics
- Network traffic volumes

The dataset was designed to include both routine network activity and simulated suspicious security events.

**Data disclaimer:** All cybersecurity records are synthetic and intended for demonstration and educational purposes. They do not represent actual security incidents, organizations, or network telemetry.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| React 19 | Application interface and component architecture |
| TypeScript | Application logic and type safety |
| Vite | Development server and build tooling |
| Recharts | Interactive data visualizations |
| PapaParse | CSV parsing and processing |
| Lucide React | Interface icons |
| Google AI Studio | AI-assisted application development |
| Gemini Pro | Synthetic dataset transformation |
| ChatGPT | Prompt engineering and project planning |
| GitHub | Source code management and portfolio publication |

---

## AI-Assisted Development Workflow

This project was developed using a human-directed, AI-assisted workflow involving multiple tools with distinct responsibilities.

**ChatGPT — Prompt Engineering & Project Planning**

Used to develop structured prompts, refine project requirements, plan the dashboard's functionality, and guide the development process.

**Gemini Pro — Data Transformation**

Used to transform the original sales dataset into a synthetic cybersecurity network events CSV.

**Google AI Studio — Application Development**

Used as the primary AI-assisted development environment to build and refine the React-based SIEM dashboard.

**Human Development & Direction**

Project concept, requirements, development direction, application iteration, testing, and final deliverable coordination were driven by the developer.

---

## Running the Application Locally

### Prerequisites

- Node.js
- npm

### Installation

Clone the repository and navigate to the project directory:

```bash
git clone <your-repository-url>
cd Google-AI-Professional-Certificate/projects/01-SENTINEL-SIEM-Dashboard
```

Install the dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local address provided by Vite in your browser. The exported project is configured to use port `3000`.

### Production Build

To create a production build:

```bash
npm run build
```

---

## Project Demonstration

A recorded demonstration of the completed SENTINEL dashboard is available here:

[Watch the SENTINEL Dashboard Demo](demo/sentinel-dashboard-demo.mp4)

---

## Project Objectives & Skills Demonstrated

- Applied generative AI to a practical data transformation task.
- Developed structured prompts for multi-stage AI-assisted workflows.
- Converted business-oriented structured data into synthetic cybersecurity telemetry.
- Applied cybersecurity and networking concepts to dashboard design.
- Built an interactive application using React and TypeScript.
- Implemented data visualization and CSV processing capabilities.
- Explored SIEM concepts, security event analysis, and incident investigation workflows.
- Used AI-assisted development tools to plan, build, and refine a functional application.

---

## Limitations & Disclaimer

SENTINEL is a simulated SIEM analytics dashboard developed for educational and portfolio purposes.

It does not ingest live network telemetry, connect to production security infrastructure, or provide real-time threat intelligence. Its visualizations and security findings are based on the synthetic dataset supplied to the application.

The project is intended to demonstrate cybersecurity analytics concepts and AI-assisted application development, not to serve as a replacement for a production SIEM platform.

---

## Author & Project Context

Developed as an independent AI and cybersecurity portfolio project alongside the Google AI Professional Certificate journey.

**Project:** SENTINEL — Security Intelligence & Network Monitoring Dashboard

**Primary Focus:** AI-Assisted Development · Cybersecurity Analytics · Data Transformation · Application Development

*Uzi, 2027*
