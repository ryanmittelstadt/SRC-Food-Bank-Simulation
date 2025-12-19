# Program Breakdown: Food Bank Distribution System
## A Socially Responsible Computing Project

### Project Context: Socially Responsible Computing
This project was developed as part of the **Socially Responsible Computing (SRC)** initiative, which integrates community-centered problems into early computer science coursework. Rather than focusing on abstract programming exercises, this project models a real-world food bank distribution system, emphasizing fairness, accountability, and limited resource management.

The broader SRC goal—*Promoting Latinx Student Retention via Community Engagement in Early CS Courses*—is reflected in how this program connects technical concepts like data structures and simulation to meaningful social impact. Students learn that computing can be a tool for community service, not just computation.

### High-Level System Overview
At its core, this Java program simulates a single-day food distribution event. It tracks registered participants, models who shows up, allocates food fairly, logs all decisions, and supports real-time lookups and walk-in participants.

The system is intentionally designed to resemble how a real food bank operates:
<br />

* **Pre-registration** for planning
* **Uncertain attendance**
* **Limited supplies**
* **Transparent recordkeeping**
* **Inclusive handling** of unexpected needs

<p align="center">
  <img src="https://i.imgur.com/GNvynki.png" height="80%" width="80%" alt="Console Output"/>
  <br />
  <i>Figure 1: Full program execution showing setup, simulation, interaction, and summary</i>
</p>

## Step 1: Reading and Structuring Registration Data
The program begins by reading participant data from `registered.csv`. Each row represents a vehicle registered to receive food, including identifying information and a requested number of servings.
<br />

This data is processed by the `RegistrationReader`, which:
* Parses each CSV row
* Instantiates a `Vehicle` object
* Stores all vehicles in a structured list

This step models how food banks rely on advance registration to estimate demand and plan responsibly. From a computing perspective, it reinforces structured file input, data validation, and object creation.

## Step 2: Building the Registry for Fast, Fair Lookup
Once all registrations are read, the program builds a custom dictionary (hash table) mapping license plates to `Vehicle` objects.
<br />

**Why this matters:**
* License plates act as unique identifiers.
* Lookups must be fast and reliable.
* Duplicate registrations must be prevented.

Instead of using Java’s built-in collections, the project implements its own **Dictionary ADT**, reinforcing understanding of hashing, collision handling, and linear probing. From a social lens, this design ensures every registered participant is treated consistently, preventing errors that could deny service.

## Step 3: Modeling Attendance on Distribution Day
On event day, the program simulates attendance rather than assuming everyone arrives.
<br />

**Key constraints:**
* At least 90% of registered participants attend.
* Remaining participants are randomly marked as no-shows.

Attending vehicles are added to a **set data structure**, which prevents duplicates and allows efficient membership checks. This reflects the real-world challenge of uncertain turnout; the simulation forces the system to adapt dynamically.

<p align="center">
  <img src="https://i.imgur.com/Tym7pjr.png" height="80%" width="80%" alt="Output File Part 2"/>
  <br />
  <i>Figure 2: Attendance decisions and service status log</i>
</p>

## Step 4: Managing Limited Food Resources
Each attending participant requests between 1 and 5 servings. To reflect real-world variability:
<br />

* A small percentage of participants may request a change.
* Increased requests are only approved if surplus food exists.

The system strictly prevents over-allocation. This is a key socially responsible design decision: **no individual can compromise the group**, and fairness is enforced algorithmically.

## Step 5: Logging for Accountability and Transparency
Every major event—attendance, servings distributed, no-shows, walk-ins—is written to `onsite_log.txt`.
<br />

This log:
* Is cleared at program start.
* Is appended to throughout execution.
* Acts as a permanent record of decisions.

Logging mirrors real nonprofit accountability practices, reinforcing the importance of traceability and transparency in socially impactful systems.

<p align="center">
  <img src="https://i.imgur.com/YyKoNyh.png" height="80%" width="80%" alt="Output File Part 1"/>
  <br />
  <i>Figure 3: Excerpt from the generated distribution log</i>
</p>

## Step 6: Interactive Lookup and Walk-In Support
After the automated simulation, the program enters an interactive console mode. A user can enter a license plate to confirm registration status or view servings received.
<br />

If the license plate is not found, the system treats the person as a **walk-in**, prompting for name and requested servings. They are only registered if the surplus allows, reflecting inclusive system design that helps unregistered members without undermining fairness.

## Step 7: Summary Statistics and System Reflection
At the end of execution, the program prints summary statistics, including:
<br />

* Total servings requested vs. distributed.
* Number of attendees and no-shows.
* Walk-in participation and remaining surplus.

These metrics encourage reflection on system efficiency, equity in resource allocation, and planning accuracy.

## Why This Project Is Socially Responsible
This program goes beyond technical correctness by embedding ethical and social considerations directly into system logic:
<br />

* **Fair allocation** is enforced by code.
* **Scarcity** is treated as a first-class constraint.
* **Accountability** is built into logging.
* **Inclusion** is balanced with sustainability.

By tying core CS concepts to a food bank scenario, the project supports the mission to make computing more meaningful and connected to community impact.
