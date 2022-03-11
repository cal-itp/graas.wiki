<img src="https://user-images.githubusercontent.com/92057994/157342792-7d2e7378-b295-43b1-a40d-d6ae7cd11a04.png" width="550" />

# Table of Contents

1. [What is GRaaS?](#what-is-graas)

2. [History of GRaaS](#history-of-graas)

3. [GRaaS Prerequisites](#graas-prerequisites)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a. [Recommended Hardware](#recommended-hardware)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b. [GTFS-RT Readiness](#gtfsrt-readiness)

4. [Field Operations](#field-operations)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a. [Ongoing Support](#ongoing-support)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b. [Troubleshooting](#troubleshooting)


## What is GRaaS?

GRaaS is a web app that creates GTFS-RT feeds using a variety of Android, iOS, and other internet-capable devices. This allows transit agencies to transmit their real-time vehicle positions and integrate them with different third-party applications that provide journey planning capabilities. 

It is comprised of the following components: 

- Flask/Python server deployed to Google App engine
- A library of Java tools
- A web app for transit vehicles to post updates
- On-board internet capable device

## History of GRaaS

The California Integrated Travel Project (Cal-ITP) launched in 2019 with specific goals to improve public transport across the state and beyond. One of the main goals of the project was to provide accurate and complete information for trip planning in real-time in a way that gave transit agencies ownership over their own data: an end to black boxes. Cal-ITP looked to create an open-source software that created open data in an open standard. Thus, GRaaS was born.

GRaaS adds to the growing number of Mobility ‘as a Service’ projects in the transit sphere. The software creates real-time data in the General Transit Feed Standard (GTFS) format: vehicle positions and service alerts. (Note: At this time, we are not providing trip updates). We’re working to make transit data open and accessible for all.

As the industry standard, GTFS-RT feeds can be read by most journey planning apps like Google Maps, Apple Maps, TransitApp, etc. Before GRaaS, transit agencies could either pay specialized companies or simply not provide real-time information. We created GRaaS to change that.

## GRaaS Prerequisites 
Running GRaaS requires a dedicated internet-capable smartphone or tablet on each transit vehicle, and a good internet connection needs to be available to ensure higher quality data points. 

### Recommended Hardware:

The team has also developed a hardware version of GRaaS (dubbed Babyshark) that is completely dedicated to transmitting GTFS data. This was developed as a solution to various issues that we found during our demonstrations using different tablets and smartphones such as screen timeouts, OS updates, and more.

You can still use GRaaS on other hardware such as tablets and smartphones. However, the following operational guidelines should be followed:

- Use an internet-enabled device, not a WiFi-only device
- Ensure that the device is connected to data, either via a SIM card or WIFI connection
- Do not lock the device as it disrupts location data
- Check that all software is up-to-date before running the app to eliminate any pop-ups which disrupt location services

The team has tested the following tablets and phones in the field and are confident in their ability to run the software:

- iPad
- Samsung Galaxy Tab

### GTFS-RT Readiness

Coming soon!

## Field Operations
The nature of the project requires that the team works closely with transit agencies to test GRaaS and to maximize its utility for agencies and riders. The process varies from one agency to another, but there are some general requirements that apply to everyone. Initially, agencies need to meet the prerequisites for running GRaaS. Once that is out of the way, the team can start setting up an agency's devices with their unique routes and provide training on the best practices of using GRaaS and maintaining good results. Outside of that, the team provides daily reports that provide agencies with technical insights on how the demonstration is running and work with them towards full deployment of the software on their fleet. 

