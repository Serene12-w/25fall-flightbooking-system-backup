# Flight Ticket Booking System

> A C++17 airline booking and operations system built for the Fall 2025 Data Structures and Algorithms course at **South China University of Technology (SCUT)**.

**Group 8 · Windows · C++17**

## Project overview

This course project models passenger booking and airline administration in one application. Passengers use a native Windows GUI to search routes and manage bookings; administrators use a console workflow to maintain airline data and plan flights. The system stores its working data in CSV files, following the course requirement to use C++ without a database.

The project focuses on applying data structures to practical workflows: direct-flight lookup, multi-leg route planning, passenger and order indexing, seat selection, loyalty-based waitlists, and crew scheduling.

## Application UI

The Windows desktop launcher used to start the passenger and administration workflows:

<p align="center">
  <img src="docs/images/flight-ticket-system-launcher.png" alt="Flight Ticket System desktop launcher" width="230">
  <br><em>Flight Ticket System launcher from the project demo.</em>
</p>

## Features

### Passenger system

- Register and sign in with passenger details.
- Search direct flights and connecting itineraries by route and date.
- Compare connecting options by travel time, fare, or number of transfers.
- Choose among First, Business, Premium Economy, and Economy cabins; handle cabin availability across connecting legs.
- Complete the reservation, payment confirmation, and check-in steps; select seats from a graphical seat map.
- View profile, loyalty tier, orders, and waitlist status; cancel eligible orders.
- Apply distance-based fares and loyalty discounts. Payment is simulated by the course application; it does not connect to a payment gateway.

### Airline administration

- Manage aircraft models, flights, crew members and aircraft qualifications.
- Review passenger records, flight status, and flight briefings.
- Generate crew flight plans with estimated distance, fuel and takeoff weight, plus alternate-airport, runway, and ATC information.
- Schedule a new flight by matching route distance to a suitable aircraft and finding a qualified, available pilot.

## Technical design

### Route search

Direct flights are looked up in a list ordered by departure airport, using binary search to find the matching range. When no direct flight is available, the system searches the airline network represented as an adjacency-list graph. Dijkstra's algorithm supports weighted connection searches such as minimum travel time or fare; breadth-first search (BFS) finds itineraries with the fewest transfers. The report also describes a cabin fallback when one leg cannot offer the selected cabin.

The presentation illustrates both the route-search flow and a weighted network example:

<p align="center">
  <img src="docs/images/connecting-flight-results.png" alt="Connecting-flight search results in the passenger GUI" width="720">
  <br><em>Example connecting-flight results from the project demo.</em>
</p>

<p align="center">
  <img src="docs/images/weighted-flight-network.png" alt="Weighted graph used to explain route planning" width="480">
  <br><em>Weighted network illustration used to explain graph-based route search.</em>
</p>

### Data structures in the application

| Structure or algorithm | Where it is used | Purpose |
| --- | --- | --- |
| `std::vector` | Flight, passenger, airport and crew collections; seat map | Dynamic storage and indexed seat selection |
| Sorted vector + binary search | Direct-flight lookup by origin | Narrow the search to flights leaving a selected airport |
| Adjacency-list graph | Airport-to-airport flight network | Find connecting itineraries and alternate airports |
| Dijkstra + BFS | Connecting-flight search | Optimize a weighted route or minimize transfers |
| `std::unordered_map` | Entity indexes and aircraft-model-to-qualified-pilot lookup | Fast average-case lookup by key |
| Custom binary search tree | Passenger index keyed by passport number | Store and find passenger records through ordered keys |
| `std::priority_queue` (max-heap) | Waitlist | Offer newly available seats according to loyalty priority |
| `std::stack` | Administrator menu navigation | Return to the previous menu state (last in, first out) |

Waitlist priority is based on loyalty tier rather than simple arrival order. The seat-selection UI uses a two-dimensional vector to represent rows and seats, while a passport-keyed index helps retrieve a passenger's orders.

<p align="center">
  <img src="docs/images/waitlist-priority-queue.png" alt="Priority queue enqueue and dequeue illustration" width="430">
  <br><em>Priority-queue model shown in the course presentation.</em>
</p>

### Flight calculations and scheduling

Airport coordinates feed a Haversine distance calculation. The application uses the estimated route distance and aircraft type to calculate fuel and flight-time estimates, and combines aircraft capacity with passenger load for takeoff-weight estimates. For planning, it searches the airport graph for a nearby alternate airport and includes available runway and ATC details in the generated plan. Automatic scheduling selects a suitable aircraft for the route and uses an aircraft-model-to-qualified-pilot index to find an available pilot.

These are course-project estimates based on the included data, not operational aviation dispatch calculations.

<p align="center">
  <img src="docs/images/haversine-distance-formula.svg" alt="Haversine formula used to estimate great-circle distance" width="760">
  <br><em>Great-circle distance calculation used by the project.</em>
</p>

## Technology and data

| Item | Details |
| --- | --- |
| Language | C++17 |
| Passenger interface | Windows GUI using the Win32 API and Common Controls |
| Administrator interface | Console menu |
| Compiler | MinGW-w64 GCC/G++ |
| Persistence | Local CSV/text files; no database |
| Third-party libraries | None reported; backend uses the C++ Standard Library |

The `data/` folder contains records for airports, aircraft, flights, crew, passengers, orders, reservations and waitlists. The application reads and updates these local files. Keep the expected CSV columns and back up the data before making manual changes.

## Build and run on Windows

Install MinGW-w64 and ensure `g++` is available in `PATH`. From the repository root, run:

```bat
test\build.bat
airline_reservation.exe
```

The batch file builds the C++17 Win32 application and writes `airline_reservation.exe` to the repository root. The repository also includes a prebuilt `FlightTicketSystem.exe`. On launch, choose the passenger GUI or administrator workflow.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/` | Application entry point, passenger UI, administration and business logic |
| `include/` | Class and module headers |
| `data/` | CSV data used by the application |
| `res/` | Windows application resources |
| `scripts/` | Release packaging scripts |
| `test/` | Build helper and minimal test stub |
| `update_reports/` | Development and update notes |

## Testing and scope

The repository does not currently contain a substantive automated test suite; `test/test_min.cpp` is a minimal stub. The project report describes manual demonstrations of passenger search, booking, payment, check-in, waitlisting, administration, scheduling, and flight-plan generation.

The application uses local files rather than a database and does not receive live flight-status, delay, or weather updates. Its route, fuel, and weight calculations are demonstrations based on the project dataset.

## Course materials

These copies have been redacted for public sharing. Passenger identifiers, student IDs, payment details, sample crew identities, and demo credentials shown in screenshots have been removed.

- [Project report (redacted PDF)](docs/FlightBookingSystem_Project_Report_Redacted.pdf)
- [Presentation slides (redacted PPTX)](docs/FlightBookingSystem_Presentation_Redacted.pptx)

## Team · Group 8

| Name / 姓名 | Contribution |
| --- | --- |
| **Zhiqian Xu (徐至谦)** · Team Lead | System architecture, interfaces, integration and repository coordination |
| Xinyue Zhang (张欣玥) | Passenger backend: search, booking, orders and waitlist |
| Zhenyu Xie (谢振宇) | Passenger GUI using Win32 |
| Yangtian Li (李扬天) | Administration, flight plans, flight creation and scheduling |
| Zicao Liao (廖子曹) | Functional test cases and data-persistence checks |
| Sizhe Wu (伍思哲) | Project data templates, documentation and reporting |

---

*Data Structures and Algorithms Course Project · Fall 2025 · South China University of Technology*

