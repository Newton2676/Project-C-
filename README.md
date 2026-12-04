# Transport Company Management System (C#)

A complete console-based management interface for a transport company, built
as an academic C# project to practice object-oriented design: inheritance,
interfaces, collections, graph algorithms and JSON persistence.

## What it does

A menu-driven console application covering the full life of a delivery
business, with eight modules:

| Module | Features |
|--------|----------|
| Clients | create and manage customers |
| Employees | manage drivers and staff, company organigram |
| Orders | create orders (origin → destination city, price, driver, vehicle), check driver availability, track delivery |
| Statistics | company-level statistics and averages |
| Ratings | client and driver ratings |
| Bonus | driver bonus computation |
| Vehicles | manage the fleet, persisted to `vehicules.json` |
| Alerts | operational alerts (staff, vehicles) |

## Architecture

- **Domain model by inheritance.** `Personne` → `Clients` / `Salariés`;
  `Vehicule` → abstract `Camion` → `CamionBenne`, `CamionCiterne`,
  `CamionFrigorifique`; plus `Camionette`. Each vehicle carries its driver.
- **City graph.** `Graphe` holds `Noeud`s (cities) and `Lien`s (roads with
  distances), maintained as an adjacency matrix. It supports neighbor queries,
  breadth-first traversal and recursive depth-first search — used to plan
  deliveries between cities.
- **Orders.** A `Commande` links a client, two cities, a price, a driver and a
  vehicle, with delivery tracking and driver-availability checks against the
  order history.
- **Company hierarchy.** `Organigramme` builds the employee tree
  (`NoeudSalarie`), and `IMoyenne` provides average computations.
- **Interfaces everywhere.** Each console module (`InterfaceClient`,
  `InterfaceCommande`, `InterfaceVehicule`...) owns its own menu loop.
- **Persistence.** All data is saved and loaded as JSON via Newtonsoft.Json
  (e.g. `vehicules.json` for the fleet).

## How to run

Requires the .NET SDK (the Newtonsoft.Json NuGet dependency is restored
automatically).

```bash
dotnet run
# or open "Projet BON.sln" in Visual Studio / Rider / VS Code
```

The main menu then offers the eight modules above; data is loaded on startup
and saved back to JSON files.
