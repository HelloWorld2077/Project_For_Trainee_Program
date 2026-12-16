# Node.js Technical Challenge — Encounter Alert System

## Project Overview

This project was developed as part of a technical challenge for a recruitment process at a security company. The goal was to process geolocation data and identify encounters between monitored individuals, generating alerts based on predefined conditions.

The challenge involved working with location records, individual relationships, and distance calculations to identify and classify different types of encounters.

**Technologies:** Node.js, JavaScript, SQLite.

## Challenge Context

The proposed system was designed to identify encounters involving monitored individuals, including:

- **Generic encounters:** interactions between monitored individuals.
- **Gang-related encounters:** interactions between individuals associated with the same gang.
- **Protective measure violations:** encounters involving an aggressor and their respective protected individual.

The challenge required processing location data, maintaining information about monitored individuals and their relationships, and detecting encounters based on their geographical positions.

## Implementation

The current implementation is organized around a data-processing workflow that retrieves location records from an endpoint, processes the information, and stores relevant data in an SQLite database.

Some of the main aspects implemented include:

- **Data processing and parsing:** retrieving location records and parsing semicolon-separated input into individual fields. A particular challenge involved handling quoted fields containing additional information, which required specific parsing logic to separate the records correctly.
- **Data persistence and relationships:** storing monitored individuals, their information, and relevant relationships in an SQLite database. The implementation also checks existing records to avoid unnecessarily creating duplicate entries.
- **Encounter detection:** using the Haversine formula to calculate geographical distances between individuals' positions and identify potential encounters based on the configured distance threshold.
- **Encounter classification:** determining the type of encounter based on the individuals involved and their registered relationships.
- **Encounter tracking:** keeping track of detected encounters to avoid registering the same encounter repeatedly and to support the generation of the corresponding output.

## Project Structure

The code is divided into separate JavaScript files, each handling a specific responsibility:

| File | Responsibility |
|---|---|
| `index.js` | Application entry point. |
| `endpoint_gathering.js` | Main data-processing workflow, including retrieving and parsing location records. |
| `equation.js` | Geographical distance calculations using the Haversine formula. |
| `server_commands.js` | Functions responsible for server-related queries. |
| `general_tools.js` | Utility functions for working with protective measure records, encounter tracking, and output generation. |
| `DB/` | Directory containing database-related files. |

This separation helps organize the implementation and keeps different responsibilities within their respective files.

## Project Status

This repository contains the implementation as it stood at the end of the technical challenge. Although several of the proposed components were developed, the solution remained incomplete.

One of the main limitations was in the database retrieval strategy. The implementation queried only the five most recent location records, rather than accounting for the number of monitored individuals and the available records. This could result in relevant positions being excluded from the encounter detection process.

A possible improvement would be to process location records in batches, using the number of monitored individuals and the available records to determine which positions should be compared. This would allow the application to process larger datasets without relying on an arbitrary fixed record limit.

This project was my first hands-on experience with Node.js and an opportunity to apply programming concepts to a practical problem involving geolocation data, database relationships, and encounter detection.
