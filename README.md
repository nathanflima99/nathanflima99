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

## Volt · AI agent for engineering operations

I’m developing **Volt** at E&S to help the team move from a quotation to a field job. Volt is the project’s internal name. The agent can find similar past quotations and check a work order’s Kanban board in **ES-Platform**.

![Volt answers questions about pending tasks. Updating a task requires human approval.](assets/volt.svg)

> “Which tests are still pending on this job?”

Volt reads the board to answer. If a technician asks it to move a relay test to *In progress*, Volt proposes the change and waits for approval. The technician’s permissions still apply.

### ES-Platform · Field service management

I’m migrating our ERP from Streamlit and SQLite to FastAPI, Next.js and PostgreSQL. That means preserving how the team prices work, follows up on quotations, syncs sales with Conta Azul and schedules field crews. Each job has its own board for tasks, equipment and deadlines.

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
