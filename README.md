# LiveKit Chimtu

A real-time communication application built using **LiveKit** that enables low-latency audio/video communication between participants. The project leverages LiveKit's WebRTC infrastructure to provide reliable, scalable, and secure real-time interactions.

## Features

* Real-time audio and video communication
* Secure room-based participant management
* Low-latency media streaming
* Screen sharing support (if enabled)
* Automatic participant join/leave handling
* LiveKit server integration
* Responsive user interface

## Tech Stack

* **Backend:** Python
* **Real-Time Communication:** LiveKit
* **Protocol:** WebRTC
* **Package Management:** pip
* **Environment Management:** Python Virtual Environment (`venv`)

## Prerequisites

* Python 3.10+
* LiveKit Server
* LiveKit API Key
* LiveKit API Secret

## Installation

Clone the repository:

```bash
git clone https://github.com/karthii33/Livekit_chimtu.git
cd Livekit_chimtu
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project root and configure:

```env
LIVEKIT_URL=
LIVEKIT_API_KEY=
LIVEKIT_API_SECRET=
```

## Running the Application

Start the application:

```bash
python main.py
```

The application will connect to the configured LiveKit server and begin handling real-time communication.

## Project Goal

The objective of this project is to demonstrate a scalable real-time communication system using LiveKit, enabling seamless collaboration through high-quality audio and video streaming.

## Future Improvements

* Authentication and authorisation
* Chat messaging
* Recording support
* AI-powered voice assistant integration
* Meeting history
* Participant analytics

## License

This project is intended for learning and development purposes.

## Author

**Karthik**

GitHub: https://github.com/karthii33
