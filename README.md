# Ripple 

**Decentralized BLE Mesh Emergency SOS System (Android)**

Ripple is a peer-to-peer emergency communication system that uses **Bluetooth Low Energy (BLE)** to propagate SOS signals across nearby devices — even without internet access. It is designed for disaster scenarios, remote areas, or network outages where traditional communication fails.

---

##  Features

*  **BLE Mesh Networking**

  * Devices broadcast and scan simultaneously
  * SOS packets hop between nearby phones

*  **Emergency SOS Broadcasting**

  * Send alerts with:

    *  Location (latitude/longitude)
    *  Status (Critical / Injured / Help)

*  **Multi-hop Relay System**

  * Packets are rebroadcast across devices
  * Hop count tracks propagation distance
  * Random delay reduces network flooding

*  **Offline-First Architecture**

  * Local storage using Room Database
  * Works fully without internet

*  **Cloud Sync (Firebase Firestore)**

  * Uploads signals when internet becomes available
  * Ensures persistence and global visibility

*  **Connectivity Awareness**

  * Automatically detects network changes
  * Sync resumes when connection is restored

*  **Live SOS Feed**

  * Displays nearby received emergency signals
  * Shows hop count and location

---

##  How It Works

1. User activates SOS

2. App:

   * Retrieves device location
   * Creates a `SosPacket`
   * Broadcasts via BLE

3. Nearby devices:

   * Scan for packets
   * Decode and store locally
   * Rebroadcast with incremented hop count

4. When internet is available:

   * Pending packets are uploaded to Firestore

This creates a **decentralized mesh network** where devices act as relays.

---

##  Architecture Overview

```
User → MainActivity → BleService → BLE Broadcast
                         ↓
                  Nearby Devices
                         ↓
                Scan → Decode → Store → Rebroadcast
                         ↓
                  Database (Room)
                         ↓
                 UploadService → Firebase
```

---

##  Project Structure

```
app/
 ├── MainActivity.java        # UI + SOS trigger
 ├── BleService.java         # BLE advertising + scanning
 ├── DatabaseService.java    # Async DB operations
 ├── RippleDatabase.java     # Room DB
 ├── SosPacket.java          # Data model
 ├── SosPacketDao.java       # DAO interface
 ├── UploadService.java      # Firestore sync
 ├── NetworkReceiver.java    # Connectivity listener
 └── ReceivedAdapter.java    # UI list adapter
```

---

##  Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ripple.git
cd ripple
```

### 2. Open in Android Studio

* Open the project folder
* Let Gradle sync

### 3. Firebase Setup (Required)

1. Go to Firebase Console
2. Create a new project
3. Add an Android app
4. Download `google-services.json`
5. Place it in:

```
app/google-services.json
```

### 4. Enable Firestore

* Create a Firestore database
* Start in test mode (for development only)

### 5. Run the app

* Use **2+ physical Android devices** (BLE required)
* Enable:

  * Bluetooth
  * Location
  * Permissions

---

## 🔐 Permissions Required

* `BLUETOOTH_SCAN`
* `BLUETOOTH_ADVERTISE`
* `BLUETOOTH_CONNECT`
* `ACCESS_FINE_LOCATION`

---

## 🧪 Testing the Mesh

1. Install app on multiple devices
2. Enable Bluetooth on all devices
3. Trigger SOS on one device
4. Observe:

   * Other devices receive signal
   * Hop count increases
   * Signals propagate across devices

---

## 💡 Inspiration

Built to explore how decentralized systems can provide **resilient emergency communication** when traditional infrastructure fails.
