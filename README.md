# ChargeScout: EV Charging Station Finder

**Find your next charge with confidence.**

ChargeScout is an interactive web application that helps electric vehicle (EV) drivers find nearby charging stations. Users can search by address, city, or landmark, view charging stations on an interactive map, and filter results based on distance, connector type, charging speed, price, and availability.

## Version 2

Version 2 upgrades the original command-line application into a web-based interface using **Streamlit**. It also introduces address-based searching through geocoding, allowing users to enter a familiar location instead of manually entering latitude and longitude coordinates.

## Features

- **Address-based search:** Enter an address, city, or landmark instead of manually entering coordinates.
- **Geocoding:** Converts the entered location into latitude and longitude coordinates using the OpenStreetMap Nominatim service.
- **Interactive map:** Displays charging stations near the searched location.
- **Search filters:** Filter stations by:
  - Maximum distance
  - Connector type
  - Minimum charging speed
  - Maximum price per kWh
  - Availability
- **Station details:** Expand individual stations to view their address, distance, connector, charging speed, price, availability, operator, number of chargers, hours, and pricing information when available.
- **Live data:** Retrieves charging station information from the ArcGIS Alternative Fueling Stations Feature Service.
- **Fallback data:** Uses an included local sample dataset if the live ArcGIS service cannot be reached.

## Requirements

- Python 3.13
- Internet connection for address geocoding and live station data
- Python packages listed in `requirements.txt`

The application was developed and tested using Python 3.13.

## Installation

### 1. Clone or download the repository

Download the project from GitHub and open a terminal in the project folder.

### 2. Install the required dependencies

Run:

```bash
python3 -m pip install -r requirements.txt
```

This installs Streamlit and Requests, which are required by the application.

## Running the Application

From the project root directory, run:

```bash
python3 -m streamlit run app.py
```

Streamlit should open the application in your web browser.

If the browser does not open automatically, the terminal will display a local address that can be opened in a browser.

## How to Use the Application

### 1. Enter a search location

Enter an address, city, or landmark in the search field under **Where are you looking for charging stations?**

For example:

```text
Iowa State University, Ames, IA
```

Click **Find Charging Stations**.

The application uses the entered location to obtain geographic coordinates. A successful search displays a confirmation message with the coordinates returned by the geocoding service.

### 2. Set search filters

Use the **Search Filters** sidebar to customize the results.

Available filters include:

- **Maximum distance (miles):** Limits how far charging stations can be from the searched location.
- **Connector type:** Select a specific connector type or leave the setting at **Any**.
- **Minimum charging speed (kW):** Shows stations meeting or exceeding the selected charging speed.
- **Maximum price ($/kWh):** Limits results based on available pricing information.
- **Show available stations only:** Limits results to stations marked as available by the source data.

Filters can be set before submitting a search.

### 3. Review search results

After a successful search, the application displays:

- A location confirmation
- The station data source
- The number of stations found
- The number of stations within the search area
- A map showing station locations
- A list of matching charging stations

The number of results depends on the search location and selected filters.

### 4. View the station map

The **Station Map** provides a geographic view of the charging stations returned by the search.

Use the map controls to zoom in or out and explore the station locations.

### 5. View station details

Charging stations are listed below the map. Select a station to expand its details.

Depending on the information available from the data source, station details may include:

- Station name
- Distance
- Address
- City and state
- Connector
- Charging speed
- Price
- Availability
- Network/operator
- Number of chargers
- Hours
- Pricing information

Some fields may display **Unknown** when the source data does not provide that information.

## Screenshots

### Search Screen

The initial application screen provides the address search field and search filters.

![ChargeScout search screen](docs/screenshots/search-screen.png)

### Search Results

After a successful search, the application displays the number of results, station map, and matching station list.

![ChargeScout search results](docs/screenshots/search-results.png)

### Station Details

Expanding a station displays additional information about that charging location.

![ChargeScout station details](docs/screenshots/station-details.png)


## Troubleshooting

### The application will not start

Make sure Python is installed and that you are running the command from the project root directory.

Try:

```bash
python3 -m pip install -r requirements.txt
```

Then run:

```bash
python3 -m streamlit run app.py
```

### The address cannot be found

Make sure the location is spelled correctly and provides enough information for the geocoding service to identify it.

Try using a more specific address, city, state, or landmark.

Address searches require an internet connection because the application uses the OpenStreetMap Nominatim geocoding service.

### No charging stations are displayed

Check the search filters, particularly:

- Maximum distance
- Connector type
- Minimum charging speed
- Maximum price
- Available stations only

A restrictive combination of filters may produce few or no matching stations.

### Live station data cannot be retrieved

The application can fall back to the included sample station dataset when the live ArcGIS service cannot be reached.

The sample dataset is intended for testing and does not represent complete, current charging-station coverage.

## Notes and Limitations

- Charging station information depends on the data provided by the ArcGIS Alternative Fueling Stations service.
- Pricing information is not available for every station.
- Charging speed information may be unavailable for some stations.
- Availability information reflects the available source data and should not be interpreted as guaranteed real-time charger occupancy.
- The local sample dataset is provided as a fallback for testing when live ArcGIS data cannot be retrieved.
- Address geocoding requires an internet connection because it uses the Nominatim service.
- The application keeps SSL certificate verification enabled for web requests.
- Because station information comes from an external data source, station details may change or become outdated.

Additional development issues and testing notes are documented in `bugs.md`.

## Project Structure

```text
ChargeScout/
├── app.py
├── geocoding.py
├── README.md
├── requirements.txt
├── LICENSE
├── bugs.md
├── CLI/
│   ├── app_backup.py
│   └── main_CH.py
├── data/
│   └── sample_stations.json
├── docs/
│   ├── original_project_spec.md
│   ├── Project Sketch_ HCI 5840 ev.pdf
│   ├── HCI 584 PROJECT SPEC.pdf
│   ├── HCI 5840 - Revised Project Spec.pdf
│   └── HCI 5840 - Versin 1 Review.pdf
└── reports/
    ├── progress_report.md
    ├── version_2_progress_report_A.md
    └── version_2_progress_report_B.md
```

### Main Files

- `app.py` — Main Streamlit application, station data retrieval, processing, filtering, map display, and user interface.
- `geocoding.py` — Converts user-entered addresses and locations into geographic coordinates.
- `requirements.txt` — Lists the Python dependencies required to run the application.
- `data/sample_stations.json` — Local sample charging-station dataset used as a fallback.
- `bugs.md` — Records known issues, resolved problems, testing results, and limitations.
- `CLI/` — Archived Version 1 command-line application files.
- `docs/` — Project specifications, reference documents, and developer documentation.
- `reports/` — Version 1 and Version 2 project progress reports.

## Data Sources

### ArcGIS Alternative Fueling Stations

The application retrieves electric vehicle charging station information from the ArcGIS Alternative Fueling Stations Feature Service.

The service provides the station information used to populate search results, map locations, and station details.

### OpenStreetMap Nominatim

The application uses the Nominatim geocoding service to convert user-entered addresses and locations into latitude and longitude coordinates.

## Version 1

The original Version 1 application used a command-line interface and required users to enter latitude and longitude manually.

Version 1 established the core functionality for:

- Retrieving charging station data
- Processing and normalizing station information
- Calculating distances
- Filtering station results
- Displaying station details

Version 2 builds on that foundation by introducing:

- A Streamlit web interface
- Address-based geocoding
- Interactive map display
- Sidebar search filters
- Expandable station details

The original Version 1 CLI files are preserved in the `CLI/` directory for reference.

## Developer Documentation

Technical information for developers is provided separately in:

`docs/developer_documentation.md`

The developer documentation covers the application architecture, modules and functions, data flow, development setup, known issues, and future work.