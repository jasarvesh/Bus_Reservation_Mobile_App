# Bus Reservation Mobile App (Buyer Side - Local)

This repository contains a **Bus Reservation mobile application** built using **Java** and **XML** in **Android Studio**. The app allows users to browse buses, book tickets, and manage reservations locally on the device without any database.

## Features

- **User Functionality**
  - Browse available buses by route and date
  - Book tickets and select seats
  - View booking history (stored locally during the session)

- **User Interface**
  - Built using **XML layouts** for a responsive and interactive design
  - Controlled entirely on the device (no external server or database required)

- **Data Storage**
  - All data is stored locally in memory (session-based)
  - No external database required

## Tech Stack

- **Frontend:** Android (Java + XML)  
- **IDE:** Android Studio  
- **Storage:** Local in-memory storage (session-based)

## Installation and Setup

### Prerequisites

- Android Studio installed
- Android SDK configured
- Java JDK 8+ installed

### Steps

1. Clone the repository:

```bash
git clone https://github.com/your-username/your-repo-name.git
Open Android Studio and select Open an existing project.

Navigate to the project folder and open it.

Let Android Studio sync and build the project.

Connect an Android device or start an emulator.

Run the application by clicking Run > Run 'app'.

Folder Structure
app/src/main/java – Java classes for activities, adapters, and models

app/src/main/res/layout – XML layout files for UI

app/src/main/res/drawable – Images and icons

app/src/main/AndroidManifest.xml – App configuration and permissions

Future Enhancements
Integrate a local SQLite database for persistent storage

Add payment functionality

Add search and filter for bus routes

Enhanced UI and session management