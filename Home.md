# Peer-to-Peer File Sharing Application

A lightweight **peer-to-peer (P2P) file sharing** application built using socket connections, designed to enable **direct file transfers up to 50 MB** without requiring a central server. This project provides a simple and efficient way to share files securely and in real-time between peers.

---

## Overview

This project allows users to share files directly between devices through **peer-to-peer connections**, avoiding any third-party storage or cloud services. The application is optimized for:

- Minimal latency
- Low memory usage
- Real-time transfer monitoring
- Simple setup for testing or private sharing

Currently, the system supports files up to **50 MB** via standard socket connections. Future iterations will expand support for larger files, resumable transfers, and WebSocket-based connections for enhanced browser compatibility.

---

## Features

- **Direct Peer-to-Peer File Transfer:** Files are sent directly between devices without intermediaries.  
- **File Size Support:** Transfer files up to 50 MB efficiently.  
- **Real-Time Progress:** Track file transfer status in real-time.  
- **No Server Storage:** All transfers are done directly between peers.  
- **Lightweight and Fast:** Minimal memory footprint and quick setup.

---

## Getting Started

### Prerequisites

- Node.js (v16+ recommended)
- npm or yarn
- Modern browser (for WebSocket features in future updates)

### Installation

```bash
# Clone the repository
git clone https://github.com/poison/BitLift

# Navigate to project directory
cd BitLift

# Install dependencies
npm install

# Start the application
npm start
