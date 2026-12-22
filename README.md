# Intelligent Transportation System

A Java Swing university project for modeling a campus transportation network and exploring graph algorithms through an interactive desktop interface.

**Stack:** Java · Swing · Graph algorithms · File I/O

## Features

- Visualize universities, connections and network capacity.
- Explore reachability, minimum spanning trees and traveling-salesperson routing.
- Manage reservations and update network data.

## Run locally

Requires a JDK and a desktop environment. Run from the repository root so the application can find its local network data.

```bash
javac *.java
java main
```

The application uses local files, including [Unies&Paths1.txt](Unies%26Paths1.txt), rather than a live traffic API.

## Source

| File | Purpose |
| --- | --- |
| [main.java](main.java) | Application entry point and UI workflows |
| [GraphPanel.java](GraphPanel.java) | Graph display |
| [GraphUtils.java](GraphUtils.java) | Graph operations |
| [MSTCalculator.java](MSTCalculator.java) | Minimum spanning tree |
| [TSPSolver.java](TSPSolver.java) | Traveling-salesperson solver |
| [Reservation.java](Reservation.java) | Reservation model |

See the [original project document](Project%20Document.pdf) for the coursework requirements.

**Scope:** local coursework prototype; no automated test suite or real-time integration is claimed.

[Engineering portfolio](https://rezayaghoubi.site/)
