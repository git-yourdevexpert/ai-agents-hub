# Available Workflows

This document details the specific workflows and technical implementation guides available in the repository.

## Smile Doctors Integration Workflows

Located in `wordpress/smiledoctors/`

### 1. Freshpaint API Workflow (`freshpaint-api-workflow.md`)

- **Purpose:** Implementation details, code examples, and migration strategies for the Freshpaint Maps integration.
- **Contents:**
  - API Request/Response Examples (Geocoding, Reverse Geocoding, Autocomplete, Place Lookup).
  - Haversine Distance Calculation (SQL and PHP implementation).
  - Complete code examples including Map Initialization and Backend AJAX handlers.
- **Target Audience:** Developers maintaining or enhancing the Freshpaint maps implementation.

### 2. Freshpaint Implementation Analysis (`freshpaint-implementation-analysis.md`)

- **Purpose:** An analysis document for the Smile Doctors location/maps system detailing the migration from Google Maps to Freshpaint Maps.
- **Contents:**
  - Executive summary and status of the migration.
  - Overviews of current Freshpaint API usage and remaining Google Maps usage.
  - Architecture patterns including coordinate handling, autocomplete integration, markers, and caching strategies.
  - Key files and custom functions reference.
  - Migration roadmap and testing checklists.
- **Target Audience:** Developers tracking the status of the migration and needing a complete architectural overview.

### 3. SDDOTCOM API Workflow (`sddotcom-api-workflow.md`)

- **Purpose:** Workflow for synchronizing SDDOTCOM API Locations and Doctors into the WordPress theme.
- **Contents:**
  - Steps to fetch all locations natively from the SDDOTCOM API.
  - Logic for determining whether to add a new location or update an existing one.
  - Flow for processing and attaching doctors to those locations.
- **Target Audience:** Developers managing or updating the WP-Cron integration and synchronizations from the SDDOTCOM APIs.
