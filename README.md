# Comic-Con-Parking-System

## Overview
This project represents the database design for a multi-zone parking management system used during large-scale events such as Comic-Con India. The system is designed to handle thousands of visitors arriving with different vehicle types across multiple days while ensuring efficient parking allocation and tracking.

## Objective
The goal of this design is to model a structured parking facility that can:
- Track vehicles entering and exiting the venue.
- Allocate appropriate parking spots based on vehicle type and availability.
- Support reserved parking for special access categories such as cosplayers with props, exhibitors, VIP guests, staff, and EV charging vehicles.
- Manage parking sessions with accurate entry and exit timestamps.
- Generate parking tickets for each visit.
- Record payment details and calculate parking charges.
- Monitor parking availability across different zones and levels.

## Key Entities

### Vehicle
Stores information about each vehicle entering the facility. A vehicle can visit the venue multiple times during the event.

### VehicleCategory
Defines the type of vehicle, such as Bike, Car, SUV, Cab, or EV. This helps in assigning suitable parking spots.

### AccessCategory
Represents special access privileges like Cosplayer, Exhibitor, VIP, Staff, or General visitors. Some parking spots may be reserved for these categories.

### ParkingZone
Represents different zones or levels within the parking facility. Each zone can contain multiple parking spots.

### ParkingSpotCategory
Defines the type of parking spot, such as Compact, Large, or EV Charging.

### ParkingSpot
Represents individual parking spaces. A spot belongs to a zone and may be reserved for a specific access category. Each spot can be reused across multiple parking sessions.

### ParkingSession
Captures each instance of a vehicle entering and exiting the facility. It records entry and exit timestamps, assigned parking spot, and calculated parking fee.

### ParkingTicket
A ticket is generated for every parking session and serves as a reference for tracking and payment.

### Payment
Stores details of payments made for parking sessions, including amount, method, status, and transaction reference.

## Design Considerations
- One vehicle can have multiple parking sessions.
- One parking spot can serve many vehicles over time.
- Parking availability is determined by checking active sessions where the exit time is not recorded.
- Reserved parking is supported through access categories.
- Payments are directly linked to parking sessions for accurate billing.
- The design is normalized to reduce redundancy and maintain data integrity.

## How to View the Diagram
The ER diagram is included in this repository as an exported image/PDF. It can also be visualized using dbdiagram.io with the provided schema code.

## Technologies Used
- PostgreSQL for relational database design.
- dbdiagram.io for ER diagram visualization.

## Conclusion
This database design provides a scalable and structured solution for managing parking operations during large events. It ensures efficient tracking of vehicles, optimized utilization of parking spaces, and seamless payment management.
