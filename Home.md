<img src="https://user-images.githubusercontent.com/92057994/157342792-7d2e7378-b295-43b1-a40d-d6ae7cd11a04.png" width="550" />

# Table of Contents

1. [What is GRaaS?](#what-is-graas)

2. [History of GRaaS](#history-of-graas)

3. [GRaaS Prerequisites](#graas-prerequisites)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a. [Recommended Hardware](#recommended-hardware)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b. [GTFS-RT Readiness](#gtfs-rt-readiness)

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

### Recommended Hardware

The team has also developed a hardware version of GRaaS (dubbed Babyshark) that is completely dedicated to transmitting GTFS data. This was developed as a solution to various issues that we found during our demonstrations using different tablets and smartphones such as screen timeouts, OS updates, and more.

You can still use GRaaS on other hardware such as tablets and smartphones. However, the following operational guidelines should be followed:

- Use an internet-enabled device, not a WiFi-only device
- Ensure that the device is connected to data, either via a SIM card or WIFI connection
- Do not lock the device as it disrupts location data
- Check that all software is up-to-date before running the app to eliminate any pop-ups which disrupt location services

The team has tested the following tablets and phones in the field and are confident in their ability to run the software:

- iPad
- Samsung Galaxy Tab
- iPhone

### GTFS-RT Readiness

The following table contains a list of items that are needed to facilitate the running of the GRaaS app. In some cases, the items are required to produce GTFS-RT. 

| Item | GTFS-RT Use Case Requirements | Associate check(s) in assessment process | Description |
| ----- | ---- | ---- | ---- |
| A GTFS Schedule feed is published | Required for GRaaS UI and prediction engine | #1: GTFS Schedule Published | A static GTFS feed must be created and hosted at a downloadable URL by the transit agency. This check is required to pass before all other checks can be completed. |
| The GTFS schedule feed is published at a permalink | Required for GRaaS UI and prediction engine | #2: GTFS schedule published at permalink | Schedule data should be published publicly at a permalink (meaning a link that is stable and does not change) that the transit provider controls. |
| All required files within a static GTFS must exist | Required for GRaaS UI and prediction engine | Subset of #6: No critical validation errors | The core files required to produce an MVP of a transit data schedule must be included in the GTFS feed. These include the following files:<br /><ul><li>agency.txt</li><li>stops.txt</li><li>routes.txt</li><li>trips.txt</li><li>stop_times.txt</li><li>calendar.txt and/or calendar_dates.txt</li></ul>This item is able to be considered satisfied if the gtfs-validator does not include the error:<ul><li>MissingRequiredFileNotice</li></ul> |
| Shapes included in GTFS Schedule | Required for GRaaS Prediction engine | #10: Valid shapes.txt published | Although the shapes.txt file is listed as optional in the GTFS spec, it must be provided for the GRaaS prediction engine to work. This data may not be required by other GTFS Realtime prediction engines. |
| Referential integrity of the dataset is required | Required for GRaaS UI and prediction engine | Subset of #6: No critical validation errors | All foreign keys in each record must refer to a defined record in the other appropriate table.<br />This item is able to be considered satisfied if the gtfs-validator does not include the errors:<br /><ul><li>DuplicateKeyNotice</li><li>ForeignKeyViolationNotice</li></ul> |
| Route/trip identifiers are required for all trips | Required for GRaaS Driver UI |Subset of #6: No critical validation errors | Each trip in trips.txt must have one or both of the following:<ul><li>A trip_headsign value</li><li>A route_short_name or route_long_name for the corresponding route</li></ul>This item is able to be considered satisfied if the gtfs-validator does not include the errors: <ul><li>RouteBothShortAndLongNameMissingNotice</li></ul> |
| Direction Identifiers are required | Required for GRaaS Driver UI | No check for this within assessment process | The GTFS+ extension file of directions.txt is required for the GRaaS Driver UI. This may not required of other Realtime systems.<br />Each trip’s direction_id should have a correspond entry in the directions.txt file. |
| General integrity of underlying data is expected | Required for GRaaS UI and prediction engine | #6: No critical validation errors | It is expected that there aren’t any major problems with the core data present within the static GTFS. As it pertains to the results of the gtfs-validator, if zero errors occur, it can be assumed that the data integrity is sufficient. It is technically possible that a GTFS Realtime system could function despite the presence of certain types of errors (particularly those that occur for fields that are not used by a GTFS-RT system), but those applicable errors may vary between each system. Some of these errors are also called out in other requirements of this doc. |
| Contents of the static GTFS data must be currently valid | Required for GRaaS UI and prediction engine | #14: Publish known changes to base schedule at least one week in advance | The static GTFS must be valid for the current day of operation. This item is able to be considered satisfied if the gtfs-validator does not include the errors:<li>FeedExpirationDateNotice</li></ul> |
| Contents of the static GTFS data must match current reality of operations | Required for GRaaS UI and prediction engine | #13: GTFS Grading Scheme Score | The static GTFS must describe the current on-the-ground operational characteristics of the transit system. All elements of the core schedule and the shapes need to match the current reality of the transit system’s operations as best as possible.<br />This particular check could be accomplished by someone manually completing a GTFS Grading Scheme assessment. |



## Field Operations
The nature of the project requires that the team works closely with transit agencies to test GRaaS and to maximize its utility for agencies and riders. The process varies from one agency to another, but there are some general requirements that apply to everyone. Initially, agencies need to meet the prerequisites for running GRaaS. Once that is out of the way, the team can start setting up an agency's devices with their unique routes and provide training on the best practices of using GRaaS and maintaining good results. Outside of that, the team provides daily reports that provide agencies with technical insights on how the demonstration is running and work with them towards full deployment of the software on their fleet. 

