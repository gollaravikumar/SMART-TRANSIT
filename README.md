# 🚌 SMART TRANSIT
### GPS Based University Bus Tracking and Alert System

SMART TRANSIT is an IoT-enabled university transportation solution designed to help students track university buses in real time and receive advance notifications before a bus reaches their selected stop.

The system consists of two Flutter mobile applications: a Driver Application that collects and uploads bus location data, and a Student Application that displays the bus location, route stops and estimated arrival times.

By combining GPS tracking, cloud-based synchronisation, digital maps and automated notifications, SMART TRANSIT aims to make university transportation more convenient and predictable.

---

## 📌 Project Overview

Students often have difficulty knowing the current location of their university bus and estimating when it will arrive at their stop. Traditional transportation systems frequently depend on fixed schedules and manual communication, which may not reflect delays or changing travel conditions.

SMART TRANSIT addresses this problem through a mobile-based tracking system that connects drivers and students using Firebase Cloud Firestore.

The driver's smartphone acts as the GPS tracking device. Its location is uploaded to the cloud approximately every five seconds. The student application receives these updates and displays the bus on Google Maps, along with route stops and estimated arrival times.

Students also receive an advance notification with vibration approximately five minutes before the bus is expected to reach their selected stop.

## 🎯 Project Objectives

- Provide live location visibility for university buses.
- Reduce students' dependence on fixed schedules and manual communication.
- Display bus locations and route stops on an interactive map.
- Estimate bus arrival times using road-route travel durations.
- Notify students before their bus reaches the selected stop.
- Provide a mobile-based solution using commonly available smartphones.

## ✨ Key Features

### 1. Driver Application
- Starts and manages a bus trip.
- Uses the smartphone's built-in GPS to collect latitude and longitude.
- Checks GPS location accuracy.
- Uploads bus location information to Firebase Cloud Firestore at approximately five-second intervals.
- Updates the bus's active status and location information.

### 2. Student Application
- Displays available bus information.
- Shows the current bus location on Google Maps.
- Displays the stops associated with the bus route.
- Allows students to follow bus movement through location updates.
- Provides estimated arrival information for upcoming stops.

### 3. Dynamic Estimated Time of Arrival (ETA)
- Uses the latest available GPS position of the bus.
- Requests road-route information from the OSRM routing service.
- Calculates estimated arrival times using the travel durations of route segments.
- Recalculates estimates when new bus location updates arrive.

The ETA calculation described in the research paper is:

**ETA at a stop = Sum of travel times of the road segments leading to that stop.**

### 4. Advance Notification and Vibration
- Monitors the estimated arrival time for the selected stop.
- Sends an advance notification approximately five minutes before expected arrival.
- Uses phone vibration to help students notice the alert without continuously watching the application.

## 🏗️ System Architecture

SMART TRANSIT uses four main components:

1. **Driver Application:** Collects GPS coordinates from the driver's smartphone.
2. **Firebase Cloud Firestore:** Stores and synchronises bus location information between applications.
3. **Student Application:** Retrieves location updates and displays bus information.
4. **ETA and Notification Module:** Uses OSRM road-route durations to estimate arrival times and trigger advance alerts.

### System Workflow

1. The driver starts a bus trip through the driver application.
2. The smartphone GPS obtains the bus's current coordinates.
3. The driver application uploads location information to Firebase Cloud Firestore.
4. The student application receives the latest location updates.
5. Google Maps displays the moving bus and the route stops.
6. The ETA module calculates approximate arrival times using OSRM.
7. The student receives an advance notification and vibration when the bus approaches the selected stop.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform mobile application development |
| Dart | Application programming language |
| Firebase Cloud Firestore | Cloud database and data synchronisation |
| GPS | Collection of geographical coordinates |
| Google Maps | Bus location and stop visualisation |
| OSRM | Road routing and travel-time estimation |
| Flutter Local Notifications | Local notification delivery |
| Vibration | Advance arrival alert feedback |

## 🧪 Implementation and Testing

The research paper describes implementation and functional testing of the Android applications, covering:

- Driver-side GPS location collection.
- Uploading and synchronising coordinates through Firestore.
- Student-side live bus tracking.
- Displaying bus stops on Google Maps.
- Estimated arrival time calculation.
- Advance notification and vibration.

During one reported GPS test, the observed accuracy was approximately **16.69 metres**. Actual GPS accuracy can vary depending on the environment and satellite signal conditions.

## ⚠️ Limitations

- GPS accuracy can vary depending on the surrounding environment.
- Location update frequency depends on internet connectivity.
- ETA values are estimates and may be affected by GPS inaccuracies and network conditions.
- The current ETA approach does not incorporate real-time traffic information.

## 🚀 Future Enhancements

The research paper identifies the following possible improvements:

- **Smartwatch Integration:** Deliver bus arrival notifications directly to a student's smartwatch.
- **Multiple Notifications:** Provide alerts at configurable intervals, such as 10, 5 and 3 minutes before arrival.
- **User-Defined Alerts:** Allow students to choose their preferred notification times.
- **Improved Notification Experience:** Enhance notification behaviour and general application usability.
- **Traffic-Aware ETA:** Explore incorporating live traffic conditions to improve arrival-time estimates.

## 💻 Installation and Setup

### Prerequisites

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Firebase project configuration
- Google Maps API configuration, where required

## 👥 Research Paper Authors

**SMART TRANSIT: IoT-Based University Bus Tracking and Alert System**
- Golla Ravi Kumar — Undergraduate, Department of CSE
- Majjari Chenna Koushik — Undergraduate, Department of CSE

**Institution:** Mohan Babu University, Tirupati, India.

## 📄 Research and Acknowledgement

This project is based on the academic research paper titled *SMART TRANSIT: IoT-Based University Bus Tracking and Alert System*.

The implementation and research contributions should be attributed to the authors listed above. Please refer to the repository's original project licence for code reuse and redistribution conditions.

## 📬 Repository

GitHub: https://github.com/gollaravikumar/SMART-TRANSIT

---

*SMART TRANSIT — Making university transportation smarter through connected mobile technology.*
