# Experiment 02 – Prototype of a Bus Ticket Booking System using Figma

**Student:** P Dhanush  
**Register number:** 192525141  
**Course outcome:** CO1  
**Tool:** Figma

## Aim
To sketch and build a simple clickable prototype of a Bus Ticket Booking System with a Login screen and a Home/Search screen.

## Problem statement
Sketch a simple prototype of a Bus Ticket Booking System using Figma.

## Software / tools required
- Figma (browser or desktop app)
- Web browser

## Theory
A prototype is an early simplified model of a software product used to collect feedback before development. A low-fidelity prototype focuses on layout, while a high-fidelity prototype includes visual styling and interactions. Figma uses Frames as artboards. In Prototype mode, elements can be connected to destination frames and previewed.

## Procedure
1. Open Figma and create a new design file.
2. Create a desktop-sized canvas for the booking interface.
3. Design the Login screen with the title Bus Ticket Booking, Username, Password and Login button.
4. Create the Home/Search screen with From, To, Travel Date and Search Buses button.
5. In Prototype mode, connect the Login button to the Home/Search frame using On Click → Navigate To.
6. Preview and test the navigation flow.

## Output – Figma prototype
[Open the Coachway Bus Ticket Booking Figma design](https://www.figma.com/design/Lv1bDGTA5ioFocR50n9csr)

The design contains:
- **Login screen:** Coachway branding, username/email field, password field and Login button.
- **Home/Search screen:** From, To and Travel Date fields with a Search Buses button.
- **Navigation:** Login button → Home/Search screen.

## Result
Thus, a two-screen Bus Ticket Booking prototype was created in Figma with editable design layers and a Login-to-Home navigation interaction.

## Viva voce questions
**1. What is a prototype?**  
An early working model of a system used to understand and validate requirements.

**2. What is a Frame in Figma?**  
A container or artboard of a fixed size in which UI elements are placed.

**3. How are two screens linked in Figma?**  
In Prototype mode, connect an element to the destination frame and choose On Click → Navigate To.

**4. Which SDLC model uses prototyping?**  
The Prototyping model, and also evolutionary or incremental models.

**5. What is the difference between a wireframe and a mock-up?**  
A wireframe is a low-fidelity layout; a mock-up is a high-fidelity static visual design.

## Implementation and visual evidence

The folder also includes a runnable, responsive HTML/CSS/JavaScript implementation preview in [index.html](./index.html). It includes the Coachway landing/search interface and a working Search buses action that reveals a sample available-bus result. The Figma design link above is the editable design artifact; this HTML page is a browser implementation preview.

![Coachway bus booking home and search implementation preview](./evidence/home-search.svg)

## Run locally

Open `index.html` in a modern web browser. No build tools or package installation are required. Use the Search available buses button to reveal the sample result.

## Premium web companion

[Open the Coachway premium bus-booking preview](../../docs/exp2/index.html). It includes a responsive home/search experience and sample journey results. The search results are demonstration data; there is no live bus inventory, seat reservation, payment gateway or booking backend.

## Figma design

[Open the editable Coachway Figma design](https://www.figma.com/design/Lv1bDGTA5ioFocR50n9csr). The repository website is a separately coded implementation preview; it is not a Figma-hosted publish URL.


## Current Figma design and premium website

- [Open current Mileway Figma design](https://www.figma.com/design/Lv1bDGTA5ioFocR50n9csr)
- [Open the premium Mileway website preview](../../docs/exp2/index.html)
- [Browse the source in GitHub](../../docs/exp2/)

The website follows the latest Mileway desktop home/search direction and includes responsive journey search, route discovery, offers and a manage-trips dialog. Search results are sample data; live operator inventory, seat locking, payment and booking services are not connected.

## Visual evidence

![Mileway home and search evidence](evidence/mileway-home.svg)

[Open the evidence graphic](evidence/mileway-home.svg). It is a documentation illustration aligned to the current Figma home frame, not a screenshot export.

## Figma Make import

[Open the imported Mileway Figma Make file](https://www.figma.com/make/jGVpSdZwCnDq0yrvowyiSI). The repository was imported into a new Figma Make file. Figma reported that its code agent did not run and preview/publishing were not verified because the Figma usage limit was reached. Open the file to continue setup and publish it from Figma.
