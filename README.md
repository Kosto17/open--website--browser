# open--website--browser
# 🌐 How the Web Works: From URL to Pixels

## Project Overview

This project explores what happens behind the scenes when a user types a website address into a web browser and presses **Enter**. Although loading a webpage appears almost instantaneous, a series of networking protocols and browser processes work together to retrieve, process, and display the requested content.

The repository explains the complete lifecycle of a web request—from translating a domain name into an IP address using the Domain Name System (DNS), establishing a reliable TCP connection, securing communication with TLS, exchanging HTTP requests and responses, to finally rendering the webpage on the user's screen through the browser's rendering engine.

Along with the theoretical explanation, this project also includes a practical analysis of a real website using Chrome DevTools, `nslookup`, and `dig` to observe DNS resolution, network requests, HTTP responses, and browser behavior.

---

# Objectives

The objectives of this project are to:

* Understand the complete process of loading a website in a browser.
* Learn how DNS translates a domain name into an IP address.
* Understand how TCP establishes reliable communication between a client and a server.
* Study how TLS encrypts communication over HTTPS.
* Analyze how HTTP requests and responses are exchanged.
* Learn how browsers parse HTML, CSS, and JavaScript to render webpages.
* Observe real network requests using Chrome DevTools.
* Perform DNS lookups using `nslookup` and `dig`.
* Document observations from a real-world website loading process.

---

# Project Documentation

The project is divided into two major parts:

## Part 1 – Browser Loading Process

This section explains the complete journey of a webpage from the moment a user enters a URL until the webpage is fully rendered on the screen.

Topics covered include:

* URL Structure
* Browser Cache
* DNS Resolution
* TCP Three-Way Handshake
* TLS Handshake
* HTTP Request
* Server Processing
* HTTP Response
* Browser Rendering
* DOM
* CSSOM
* Render Tree
* Layout
* Paint
* GPU Compositing

---

## Part 2 – DNS & Network Analysis

This section demonstrates the practical investigation of a live website.

The analysis includes:

* Inspecting browser network requests using Chrome DevTools.
* Performing DNS lookups using `nslookup`.
* Verifying DNS records using `dig`.
* Examining HTTP request methods.
* Observing HTTP status codes.
* Inspecting response headers.
* Capturing screenshots of browser network activity.
* Recording observations from the network analysis.

---

# Technologies & Tools Used

* Google Chrome
* Chrome DevTools
* DNS
* TCP/IP
* TLS/SSL
* HTTP/HTTPS
* `nslookup`
* `dig`
* Git
* GitHub
* Markdown

---

# Skills Demonstrated

This project demonstrates an understanding of:

* Computer Networking Fundamentals
* Web Communication Protocols
* Browser Architecture
* DNS Resolution
* HTTP & HTTPS
* Browser Developer Tools
* Network Request Analysis
* Technical Documentation
* Git & GitHub

---

# Repository Contents

* `README.md` – Project overview and documentation guide.
* `docs/01-browser-loading-process.md` – Detailed explanation of how a browser loads a website.
* `docs/02-dns-network-analysis.md` – Practical DNS and network request analysis.
* `screenshots/` – Chrome DevTools, `nslookup`, and `dig` screenshots used during the investigation.

---

# Practical Website

The practical investigation in this repository is performed using:

**Website:** `https://shorterloop.com`

---

# Future Improvements

Potential future enhancements include:

* Packet-level analysis using Wireshark.
* HTTP/2 and HTTP/3 comparison.
* Browser caching demonstrations.
* CDN and load balancing analysis.
* Performance metrics using Chrome Lighthouse.

---

# License

This project is created for educational purposes to understand browser networking, DNS resolution, and the complete lifecycle of loading a website.

