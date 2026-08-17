# AnnSeva

**AnnSeva** is a full-stack food donation and waste management platform that connects food donors, NGOs, and delivery agents to improve food distribution and reduce food waste.

**Top 10 — Microsoft Innovation Hackathon**

🔗 **Live Demo:** https://ann-seva-gamma.vercel.app/
🔗 **GitHub:** https://github.com/sehajatin-jpg/AnnSeva

## Features

* **Food Donation** — Volunteers can donate surplus food through the platform.
* **NGO Management** — NGOs can review and perform quality checks on donated food.
* **Distribution Workflow** — Approved food is passed through the distribution process.
* **Waste Management** — Rejected food can be routed to the waste-management workflow.
* **Biodegradable Routing** — Supports responsible handling of food waste.
* **Authentication** — Role-based workflows for different users.
* **REST APIs** — Frontend communicates with backend services through APIs.

## Tech Stack

**Frontend:** React.js
**Backend:** Node.js, Express.js
**Database:** MongoDB, Mongoose
**Architecture:** Microservices
**Authentication:** JWT
**Deployment:** Vercel

## Architecture

AnnSeva was initially developed using a **monolithic architecture** and was later converted into a **microservices architecture** to make the backend more modular and scalable.

```text id="v0wq7j"
React Frontend
      ↓
Backend Services
      ↓
┌──────────┬──────────┬──────────────┐
│ Donation │   NGO    │ Distribution │
│ Service  │ Service  │   Service    │
└──────────┴──────────┴──────────────┘
      ↓
   MongoDB
```

## Workflow

```text id="n0b9tp"
Volunteer
    ↓
NGO Quality Check
    ↓
Approved → Distribution
    ↓
Rejected → Waste Management
```

## Challenge & Learning

The biggest challenge was converting the existing monolithic backend into **microservices**, as this was my first project using the architecture.

Connecting the React frontend with multiple backend services was also challenging compared to working with a single backend. It helped me understand API communication, service separation, authentication, environment configuration, and the practical challenges of building distributed applications.

## Achievement

AnnSeva was developed for the **Microsoft Innovation Hackathon** and successfully placed in the **Top 10**.

The project gave me hands-on experience with **microservices, full-stack development, REST APIs, and system architecture**, while solving a real-world problem around food waste and distribution.
