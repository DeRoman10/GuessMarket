# GuessMarket

GuessMarket is a full-stack, Polymarket-inspired prediction market platform built in Java. It supports multi-user event trading through dual pricing engines (LMSR and Order Book), concurrent client-server communication over Apache Tomcat, and a responsive multi-theme JavaFX desktop client.

## Key Features

- **Dual Trading Engines:** Built from scratch to support both an **LMSR (Logarithmic Market Scoring Rule)** automated market maker and a full **Order Book** engine with share minting and custom min/max heaps for order matching.
- **XML Event Ingestion & Validation:** Supports cumulative XML event file uploads parsed and validated via JAXB. The uploading user is automatically assigned as the Market Maker (MM), with zero persistent server-side file storage.
- **Client-Server Architecture:** Powered by Apache Tomcat HTTP Servlets with unique username-based login, user balances, funding actions, full trade history, and in-memory state management.
- **Real-Time Polling & Live Chat:** Pull-based auto-updates (0.5–2s polling intervals) keep market prices, order books, portfolios, and multi-user chat synchronized across concurrent clients.
- **Responsive JavaFX Desktop Client:** Modular desktop interface with dynamic resizing and multi-theme support.

## Architecture Overview

The project is organized into a strict multi-module structure separating domain models, passive business logic, server endpoints, and UI layers into standalone JAR/WAR artifacts:

- **Engine / Core Module:** Passive trading logic, LMSR pricing calculations, Order Book matching (custom min/max heaps), share minting, and JAXB XML loading/validation.
- **DTO / Data Entities Module:** Shared immutable data transfer objects used for communication between the server and desktop client.
- **Server Module (`GuessMarketServer.war`):** Apache Tomcat HTTP servlets handling authentication, XML uploads, trade execution, portfolio queries, and chat endpoints.
- **Desktop Client Module:** JavaFX client communicating with the Tomcat server over HTTP with scheduled background polling (`refreshData`).

## Tech Stack

- **Language:** Java
- **Backend & Networking:** Apache Tomcat, HTTP Servlets
- **Desktop UI:** JavaFX (JavaFX SDK 26.0.2)
- **Data & Serialization:** JAXB / XML, JSON
- **Core Concepts:** Object-Oriented Programming (OOP), Custom Data Structures (Min/Max Heaps), Concurrency, Multi-Module Packaging (JAR/WAR)

## Getting Started

### Prerequisites
- JDK 25+
- Apache Tomcat
- JavaFX SDK (26.0.2)

### Running the Server
1. Deploy `GuessMarketServer.war` into your Apache Tomcat `webapps` directory.
2. Start the Tomcat server.

### Running the Client
1. Navigate to the client directory.
2. Launch the desktop client using `run.bat` (configured with the JavaFX SDK module path).
3. Enter a unique username to log in, upload an XML event file, or start trading on active markets.

## Author

**Harel Ben Abir**
- GitHub: https://github.com/DeRoman10
- LinkedIn: https://www.linkedin.com/in/harel-ben-abir
