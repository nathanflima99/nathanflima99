<div align="center">

# Nathan Ferreira de Lima

**Systems Analyst · Mechatronics Technician**

Power Systems · Embedded Systems · Industrial AI · Engineering Software

*I build software that understands the physical world.*

[Português (Brasil)](https://github.com/nathanflima99/nathanflima99/blob/main/README.pt-BR.md) · [Public code](https://github.com/nathanflima99/ai-sales-agent-challenge)

</div>

At **E&S Sistemas Elétricos** in Guarulhos, Brazil, I work on protection, testing and commissioning of medium- and low-voltage installations. I also build tools for the people who quote the work, plan the job and carry out the tests.

## Cabin Builder · Power systems

**Pilot with AI Training Lab.** I’m testing how to reuse one substation survey to draw a single-line diagram, check the network with **pandapower** and generate an editable **IFC** model.

![Cabin Builder pilot. A site survey feeds a network model for single-line diagrams, network checks and BIM.](assets/cabin-builder.svg)

In a trial with synthetic data, a local **Qwen** model reproduced the connections between five supported components. The network check then caught a transformer with no power rating, voltages or impedance. The system blocked the study and listed the missing nameplate data for the field crew.

## ES-Platform & Volt · Applied AI

I’m building a multi-tenant ERP that connects quotations, customer conversations, scheduling and work orders. Each job has a Kanban board where the team tracks tasks, equipment and deadlines.

**Volt** can check what’s pending on a job and propose updates to its board. Of its 46 board tools, 12 read data and 34 make changes. Every change requires human approval and runs with the requesting user’s permissions.

## FleetBox · Embedded systems

**Prototype.** A driver taps an NFC card. The goal is for the ESP32 to record the trip using GNSS, keep a local copy when coverage drops and sync over 4G when the connection returns. I’m also working on the PCB and enclosure in **KiCad** and **FreeCAD**.

![FleetBox design. An ESP32 combines NFC driver identification and GNSS position data for 4G synchronization with fleet management software.](assets/fleetbox.svg)

## At the bench

- **Electrical test equipment** — Modernizing current injection equipment and developing PIC and STM32 instrumentation for relay and circuit breaker tests.
- **PCB Factory** — Testing how to turn Gerber and Excellon files into laser and CNC jobs with GRBL.
- **TV-2000** — Working on the design of a machine that uses heat and vacuum to treat transformer insulating oil.

## Public project

### [AI Sales Agent](https://github.com/nathanflima99/ai-sales-agent-challenge)

Ask a question about **203,635 sales records** and inspect the SQL behind the answer. The language model interprets the question, DuckDB computes the figures and the API returns the query alongside the result.

---

**Software** · Python, TypeScript, C/C++, FastAPI, Next.js, PostgreSQL, PySide6  
**AI & automation** · Ollama, Qwen, MCP, n8n, Docker, Linux, GitHub Actions  
**Hardware & engineering** · ESP-IDF, PIC, STM32, KiCad, FreeCAD, pandapower, IfcOpenShell
