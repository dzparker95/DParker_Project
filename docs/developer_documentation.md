# Developer Documentation
## EV Charging Station Locator — Version 2

## 1. Project Overview

The EV Charging Station Locator is a Python-based web application that helps electric vehicle (EV) drivers find nearby charging stations. Version 2 replaces the original command-line interface with an interactive web interface built using Streamlit.

Users can enter an address, city, or landmark to search for nearby charging stations. The application converts the entered location into geographic coordinates, retrieves station information from the ArcGIS Alternative Fueling Stations Feature Service, and displays matching results on a map and in expandable station details.

If the live ArcGIS service cannot be reached, the application uses a local JSON dataset as a fallback.

### Project Goals

- Provide an accessible, interactive interface for locating EV charging stations.
- Allow users to search by address instead of manually entering latitude and longitude.
- Display nearby charging stations on a map.
- Allow users to filter stations by distance, connector type, charging speed, price, and availability.
- Retrieve live station information when the external service is available.
- Preserve basic search functionality through a local sample dataset when live station retrieval fails.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.13 | Application programming language |
| Streamlit | Web interface and interactive controls |
| Requests | HTTP requests to external services |
| ArcGIS Feature Service | Live EV charging station data |
| OpenStreetMap Nominatim | Address and location geocoding |
| JSON | Local sample data and API response processing |
| Git and GitHub | Version control and project collaboration |

### External Data Sources

**ArcGIS Alternative Fueling Stations Feature Service**

The application uses the Alternative Fueling Stations Feature Service to retrieve electric vehicle charging station records.

Service endpoint:

https://services.arcgis.com/xOi1kZaI0eWDREZv/ArcGIS/rest/services/Alternative_Fueling_Stations/FeatureServer/0/query

The application requests electric charging stations within a 25-mile search radius of the supplied coordinates. It requests up to 100 records per query.

**OpenStreetMap Nominatim**

Nominatim converts user-entered addresses, cities, landmarks, and place names into geographic coordinates.

Geocoding endpoint:

https://nominatim.openstreetmap.org/search

The application requests the first matching result and extracts its latitude and longitude.

Both external services require an internet connection. No API keys are currently required by the application.

## 3. Project Structure

The project is organized to separate application code, geocoding functionality, documentation, sample data, and archived Version 1 code.

```text
DParker_Project/
│
├── app.py
├── geocoding.py
├── requirements.txt
├── README.md
├── bugs.md
├── LICENSE
├── .gitignore
│
├── data/
│   └── sample_stations.json
│
├── docs/
│   ├── developer_documentation.md
│   ├── original_project_spec.md
│   ├── HCI 584 PROJECT SPEC.pdf
│   ├── HCI 5840 - Revised Project Spec.pdf
│   ├── HCI 5840 - Versin 1 Review.pdf
│   ├── Project Sketch_ HCI 5840 ev.pdf
│   │
│   └── screenshots/
│       ├── search-screen.png
│       ├── search-results.png
│       └── station-details.png
│
├── reports/
│   ├── progress_report.md
│   ├── version_2_progress_report_A.md
│   └── version_2_progress_report_B.md
│
└── CLI/
    ├── app_backup.py
    └── main_CH.py
```

### Important Files

- **app.py:** Main Streamlit application. Handles station retrieval, data processing, filtering, formatting, and the user interface.
- **geocoding.py:** Converts user-entered locations into geographic coordinates using Nominatim.
- **requirements.txt:** Lists the Python dependencies required to run the application.
- **data/sample_stations.json:** Local sample dataset used when live ArcGIS station retrieval fails.
- **README.md:** User's Guide containing installation, startup, usage instructions, screenshots, and troubleshooting.
- **bugs.md:** Tracks known limitations, resolved issues, and testing results.
- **docs/developer_documentation.md:** Technical documentation for future developers.
- **CLI/:** Contains archived Version 1 command-line application files retained for reference.

## 4. Installation and Development Setup

### Requirements

- Python 3.13
- pip (Python package installer)
- Internet connection for address geocoding and live station retrieval
- A code editor, such as Visual Studio Code

### Install Dependencies

Open a terminal in the project root directory.

Install the required packages:

```bash
python3 -m pip install -r requirements.txt
```

The `requirements.txt` file contains:

```text
requests>=2.31,<3
streamlit
```

### Run the Application

From the project root directory, execute:

```bash
python3 -m streamlit run app.py
```

Streamlit starts the local web application and provides a URL in the terminal, typically:

```text
http://localhost:8501
```

Open the provided URL in a web browser to use the application.

To stop the application, press `Control + C` in the terminal.

### Dependency Management

If additional Python packages are introduced, add them to `requirements.txt` so other developers can install the same dependencies.

## 5. Application Architecture

The application uses two primary Python modules:

- `app.py` manages the main application workflow and user interface.
- `geocoding.py` handles address-to-coordinate conversion.

The application follows a straightforward data flow:

1. The user enters an address or location.
2. `geocode_address()` sends the location to OpenStreetMap Nominatim.
3. Nominatim returns geographic coordinates.
4. `get_charging_stations()` requests nearby station records from ArcGIS.
5. The application converts live records into a consistent internal station structure.
6. If live retrieval fails, the application loads the local sample dataset.
7. `filter_stations()` applies the user's selected filters.
8. Streamlit displays the matching stations, map, and expandable station details.

## 6. Code Walkthrough

### 6.1 app.py

The main application contains the data retrieval, processing, filtering, formatting, and interface functions.

#### Configuration and Data Sources

At the beginning of `app.py`, the application imports its required modules and defines the local sample dataset path, ArcGIS query endpoint, and requested ArcGIS fields.

Important imports include:

- `json` for reading and processing JSON data.
- `math` for geographic distance calculations.
- `Path` for locating the local sample dataset.
- `requests` for HTTP requests.
- `ast` for safely interpreting Python-style data representations returned in charging-unit information.

The application requests specific ArcGIS fields rather than relying on every available field in the service.

#### Data Loading and Retrieval

**`load_sample_stations()`**

Loads the local `data/sample_stations.json` file and returns its contents.

This function supports fallback operation when live ArcGIS data cannot be retrieved.

**`calculate_distance_miles(lat1, lon1, lat2, lon2)`**

Calculates the approximate straight-line distance between two geographic coordinates using the Haversine formula.

The function uses an Earth radius of 3,958.8 miles and returns the calculated distance in miles.

**`fetch_arcgis_stations(latitude, longitude, max_results=100)`**

Sends an HTTP GET request to the ArcGIS Feature Service.

The request:
- Retrieves records identified as electric charging stations.
- Uses the supplied latitude and longitude as the search point.
- Searches within a 25-mile radius.
- Requests up to 100 records by default.
- Requests the configured station attributes.
- Uses a 15-second request timeout.

The function checks the HTTP response and examines the returned JSON for ArcGIS errors. It returns the decoded response when successful.

SSL certificate verification remains enabled.

#### Data Parsing and Normalization

**`parse_power_kw(charging_units)`**

Extracts charging power values from the ArcGIS charging-unit information.

Charging-unit data may be returned as a JSON string or a Python-style string representation. The function attempts to interpret both formats and recursively searches nested dictionaries and lists for numeric charging-power values.

It returns the highest available power value in kilowatts or `None` when no usable value is found.

**`parse_price_per_kwh(pricing_text)`**

Attempts to extract a numeric price-per-kWh value from the station's pricing information.

The function looks for the `/kWh` marker and extracts the numeric value immediately preceding it.

If the pricing information is missing or does not contain a recognizable value, the function returns `None`.

This is a simplified parser and does not interpret every possible pricing arrangement.

**`map_status(status_code)`**

Converts ArcGIS status codes into readable labels:

- `E`: Available
- `T`: Temporarily unavailable
- `P`: Planned
- Other or missing values: Unknown

**`normalize_arcgis_station(raw_station, user_latitude, user_longitude)`**

Converts an individual ArcGIS station record into the standardized dictionary structure used by the application.

The function:
- Extracts station coordinates.
- Calculates the distance from the user's search location.
- Retrieves connector information.
- Extracts charging power and pricing.
- Calculates the total number of chargers from available charger counts.
- Formats the station address.
- Determines availability using access and status information.
- Extracts operator, hours, and pricing details.

Missing values are represented using `None`, empty strings, or `"Unknown"` depending on the field.

The standardized station dictionary allows the rest of the application to work with consistent field names rather than directly accessing the original ArcGIS attributes.

**`get_charging_stations(latitude, longitude)`**

Coordinates the live data retrieval and fallback process.

The function first calls `fetch_arcgis_stations()` and normalizes the returned station records.

Stations without valid calculated distances are excluded from the live results.

If live retrieval or processing fails due to a handled request, data, or file error, the application prints an error message and loads the local sample dataset instead.

The function returns two values:

- A list of station records.
- A label identifying the data source, either `"ArcGIS Alternative Fueling Stations"` or `"local sample data"`.

The data-source label is used by the interface to inform users when fallback data is displayed.

#### Filtering

**`filter_stations(stations, max_distance=None, connector=None, min_power=None, max_price=None, available_only=False)`**

Applies the selected search filters to the station records.

Supported filters:

- Maximum distance in miles.
- Connector type.
- Minimum charging power in kilowatts.
- Maximum price per kilowatt-hour.
- Available stations only.

Stations that do not satisfy the selected filters are excluded.

When a numeric filter is active, stations with missing values for that attribute are also excluded.

The function sorts the remaining stations by distance, with the closest stations appearing first.

#### Display Formatting

The following functions format numeric values for presentation:

- **`format_distance(value)`:** Formats distance in miles to one decimal place.
- **`format_power(value)`:** Formats charging power in kilowatts.
- **`format_price(value)`:** Formats price as dollars per kilowatt-hour to two decimal places.

When a value is unavailable or not numeric, these functions return `"Unknown"`.

#### Main Interface

**`main()`**

Runs the Streamlit application and coordinates the user interaction workflow.

The function:
1. Configures the Streamlit page.
2. Displays the application title and introductory text.
3. Creates the address search form.
4. Creates sidebar search filters.
5. Validates the submitted address.
6. Calls the geocoding module to retrieve coordinates.
7. Retrieves nearby charging stations.
8. Applies the selected filters.
9. Displays result counts and a map.
10. Displays individual station details in expandable sections.

The interface uses Streamlit components including:

- `st.set_page_config()`
- `st.title()`
- `st.form()`
- `st.text_input()`
- `st.form_submit_button()`
- `st.sidebar`
- `st.spinner()`
- `st.success()`
- `st.error()`
- `st.warning()`
- `st.metric()`
- `st.map()`
- `st.expander()`

The application entry point calls `main()` when `app.py` is executed as the main program.

### 6.2 geocoding.py

This module separates address geocoding from the main application logic.

**`geocode_address(address)`**

Accepts a street address, city, landmark, or place name and sends a request to OpenStreetMap Nominatim.

The request includes:
- The user-entered location.
- JSON response format (`jsonv2`).
- A result limit of one.
- A descriptive User-Agent header.
- A 15-second timeout.

The function checks the HTTP response and converts the returned latitude and longitude into floating-point values.

It returns:

- A tuple containing `(latitude, longitude)` when a match is found.
- `None` when no matching location is returned.

If the HTTP request fails, the function raises a `requests.RequestException`, which is handled by the main application.

## 7. User Interaction Flow

The application is designed around a simple location-search workflow.

### Step 1: Enter a Location

The user enters an address, city, or landmark into the main search field.

### Step 2: Select Search Filters

The sidebar provides controls for:
- Maximum distance.
- Connector type.
- Minimum charging speed.
- Maximum price.
- Available stations only.

### Step 3: Submit the Search

The application validates the entered location and uses Nominatim to retrieve geographic coordinates.

### Step 4: Retrieve Station Data

The application requests nearby charging stations from ArcGIS. If live station retrieval fails, it loads the local sample dataset.

### Step 5: Review Results

The application displays the matching station count, retrieved station count, and an interactive map.

### Step 6: Expand Station Details

Users can expand individual station entries to review additional information about each charging location.

## 8. Data Handling and Error Handling

### Missing Data

The external station dataset does not consistently contain every field.

The application handles missing values by displaying `"Unknown"` where appropriate.

Numeric filters exclude records when the required numeric information is unavailable. For example, a station without a known price is excluded when a maximum-price filter is active.

### Live Data Failure

When the ArcGIS service cannot be reached or returns an error, the application attempts to load the local sample dataset.

The interface displays a warning when fallback data is being used.

### Geocoding Failure

If Nominatim cannot find a matching location, the application displays a message asking the user to try a more specific address.

If the geocoding request fails, the application displays an error message rather than proceeding with an invalid location.

### Security and Network Requests

The application uses the Requests library for external HTTP requests.

Requests include a timeout to prevent indefinite waiting. SSL certificate verification remains enabled; the application does not disable certificate verification to bypass connection errors.

The project does not currently require API keys or contain a deployment secrets configuration.

## 9. Testing and Validation

Version 2 was tested using Iowa State University in Ames, Iowa, as the search location.

The following results were recorded during testing:

| Test | Recorded Result |
|---|---|
| Address geocoding | Passed |
| Live ArcGIS retrieval | 47 stations returned |
| Map display | Passed |
| Available-only filter | 43 stations returned |
| CCS connector filter | 14 stations returned |
| Minimum charging power of 50 kW | 12 stations returned |
| Maximum distance of 5 miles | 25 stations returned |
| Invalid address handling | Passed |
| Pricing filter | Limited by missing source data |

These counts are historical test results. Live results may vary as the external station dataset changes.

For additional issue details and reproduction information, see `bugs.md`.

## 10. Known Issues and Limitations

### Missing Pricing Information

The ArcGIS service does not consistently provide a numeric price-per-kWh value.

Stations without a recognizable numeric price display `"Unknown"` and are excluded when a maximum-price filter is active.

### Missing Charging Power Information

Charging power is extracted from the charging-unit information when a numeric value is available.

If the source does not provide a usable value, the application displays `"Unknown"` and excludes that station when a minimum-power filter is active.

### Availability Limitations

The application uses station status and access information supplied by the data source.

This information does not guarantee real-time charger occupancy or confirm that a charger is currently available for use.

### Internet Dependency

Address searches require access to OpenStreetMap Nominatim.

Live station retrieval requires access to the ArcGIS service. The local sample dataset provides a fallback for station retrieval but does not replace the geocoding service.

### Pricing Interpretation

The current price parser recognizes a simple numeric value immediately preceding `/kWh`. More complex pricing arrangements may not be interpreted correctly.

### Fallback Data Structure

Live ArcGIS records are normalized before filtering and display. Local sample records are loaded directly from JSON. Future changes to the station data structure should keep both data sources compatible with the functions that process and display station records.

## 11. Future Development Recommendations

Potential improvements include:

1. Improve pricing extraction to support additional pricing formats and charging fee structures.
2. Improve charging power parsing and handling of incomplete charging-unit information.
3. Integrate a more reliable source of real-time charger availability where available.
4. Improve fallback data validation to ensure local and live station records follow the same structure.
5. Add automated tests for geocoding, data normalization, filtering, and error handling.
6. Improve error logging so developers can diagnose external service failures without relying only on terminal output.
7. Add additional map interactions and station-selection features.
8. Improve handling of connector combinations and station-specific access restrictions.

## 12. Maintenance and Development Notes

When modifying the application:

- Keep the main application entry point