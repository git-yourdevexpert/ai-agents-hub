# Freshpaint Maps - Technical Reference & Migration Guide  

**Purpose:** Implementation details, code examples, and migration strategies  
**For:** Developers maintaining or enhancing the Freshpaint maps implementation

---

## Section 1: API Request/Response Examples

### 1.1 Geocoding API

**Request:**
```php
// File: template-locations.php, lines 84-102
$url = sprintf(
    'https://freshpaint-hipaa-maps.com/v2/geocode?token=%s',
    $freshpaint_environment_id
);

$response = wp_remote_post($url, [
    'headers' => [
        'Content-Type' => 'application/json',
        'Accept'       => 'application/json',
    ],
    'body' => wp_json_encode([
        'QueryText'  => $sanitized_address,
        'MaxResults' => 1,
    ]),
]);
```

**Response Structure:**
```json
{
  "ResultItems": [
    {
      "Position": [-77.43, 37.54],
      "Title": "123 Main St, Richmond, VA 23219",
      "Address": {
        "Locality": "Richmond",
        "Region": {
          "Name": "Virginia",
          "Code": "VA"
        },
        "PostalCode": "23219",
        "Country": {
          "Name": "United States",
          "Code": "US"
        }
      },
      "PlaceId": "uuid-of-place-123"
    }
  ]
}
```

**Processing in PHP:**
```php
if (!empty($data['ResultItems'][0]['Position'])) {
    $longitude = $data['ResultItems'][0]['Position'][0];  // -77.43
    $latitude  = $data['ResultItems'][0]['Position'][1];  // 37.54
    $postal_code = $data['ResultItems'][0]['Address']['PostalCode'];
    $place_id = $data['ResultItems'][0]['PlaceId'];
}
```

---

### 1.2 Reverse Geocoding API

**Request:**
```php
// File: includes/ajax.php, lines 30-42
$response = wp_remote_post(
    "https://freshpaint-hipaa-maps.com/v2/reverseGeocode?token={$freshpaint_token}",
    [
        'headers' => [
            'Content-Type' => 'application/json',
            'Accept'       => 'application/json',
        ],
        'body' => wp_json_encode([
            'Position' => [(float)$lng, (float)$lat]  // ⚠️ Order: [lng, lat]
        ]),
        'timeout' => 15
    ]
);
```

**Response Structure:**
```json
{
  "Items": [
    {
      "Address": {
        "Locality": "Richmond",
        "Region": {
          "Name": "Virginia",
          "Code": "VA"
        },
        "PostalCode": "23219",
        "Country": {
          "Name": "United States"
        }
      },
      "Distance": 0.045
    }
  ]
}
```

**Processing in PHP:**
```php
$postal_code = '';
$state_code = '';

if (!empty($data->Items)) {
    foreach ($data->Items as $item) {
        if (!empty($item->Address->PostalCode)) {
            $postal_code = $item->Address->PostalCode;
        }
        if (!empty($item->Address->Region->Code)) {
            $state_code = $item->Address->Region->Code;
        }
        break;  // First result
    }
}
```

---

### 1.3 Autocomplete API

**Request:**
```javascript
// File: assets/js/locations.js, lines 110-125
fetch(autocompleteURL, {
    method: 'POST',
    headers: {
        'Accept': 'application/json',
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        QueryText: query,              // e.g. "springfield va"
        MaxResults: 5,
        Filter: {
            IncludeCountries: ["USA"],
            IncludeRegions: ["VA", "MD", "DC"]  // Optional: only for Perkspot
        }
    })
})
```

**Response Structure:**
```json
{
  "ResultItems": [
    {
      "PlaceId": "place-uuid-456",
      "Title": "Springfield, VA",
      "Locality": "Springfield",
      "Region": {
        "Name": "Virginia",
        "Code": "VA"
      },
      "Country": {
        "Name": "United States"
      }
    },
    {
      "PlaceId": "place-uuid-789",
      "Title": "123 Main St, Springfield, VA",
      "Address": {
        "StreetAddress": "123 Main St",
        "Locality": "Springfield",
        "PostalCode": "22150"
      }
    }
  ]
}
```

**Processing in JavaScript:**
```javascript
// In getItems() callback
const data = await response.json();
return data.ResultItems || [];

// In templates
templates: {
    item({ item, html }) {
        return html`
            <div class="autocomplete-item">
                ${item.Title}
            </div>
        `;
    }
}

// In onSelect
async onSelect({ item }) {
    const place = await lookupPlaceID(item.PlaceId);
    console.log('Selected:', place);
}
```

---

### 1.4 Place Lookup API

**Request:**
```javascript
// File: assets/js/partials/site_scripts.js
const placeURL = `https://freshpaint-hipaa-maps.com/v2/place/${placeId}?token=${token}`;

fetch(placeURL, {
    headers: {
        'Accept': 'application/json'
    }
})
```

**Response Structure:**
```json
{
  "PlaceId": "place-uuid-456",
  "Title": "123 Main St, Springfield, VA 22150",
  "Position": [-77.4743, 37.5407],
  "Address": {
    "StreetAddress": "123 Main St",
    "Locality": "Springfield",
    "Region": {
      "Name": "Virginia",
      "Code": "VA"
    },
    "PostalCode": "22150",
    "Country": {
      "Name": "United States",
      "Code": "US"
    }
  },
  "Features": [
    "POINT_OF_INTEREST",
    "PLACE"
  ]
}
```

**Processing:**
```javascript
const place = await response.json();
const lng = place.Position[0];  // -77.4743
const lat = place.Position[1];  // 37.5407

// Extract address components
const address = [
    place.Address?.StreetAddress,
    place.Address?.Locality,
    place.Address?.Region?.Name
].filter(Boolean).join(', ');
```

---

## Section 2: Haversine Distance Calculation

**Formula Used:** Great Circle Distance (Haversine)  
**File:** [includes/custom.php](includes/custom.php#L400-L440)  
**Database:** SQL with MySQL/MySQL functions

**SQL Implementation:**
```sql
SELECT DISTINCT p.ID,
    p.post_title,
    latitude.meta_value as locLat,
    longitude.meta_value as locLong,
    ( 3959 * acos(
        cos( radians( %s ) )           -- input latitude
        * cos( radians( latitude.meta_value ) )
        * cos( radians( longitude.meta_value ) - radians( %s ) )  -- input longitude
        + sin( radians( %s ) )          -- input latitude again
        * sin( radians( latitude.meta_value ) )
    )) AS distance
FROM {$wpdb->posts} p
INNER JOIN {$wpdb->postmeta} latitude ON p.ID = latitude.post_id
INNER JOIN {$wpdb->postmeta} longitude ON p.ID = longitude.post_id
WHERE p.post_type = 'locations'
    AND p.post_status = 'publish'
    AND latitude.meta_key = 'latitude'
    AND longitude.meta_key = 'longitude'
HAVING distance < %d
ORDER BY distance ASC
```

**PHP Implementation:**
```php
function smiledoctors_get_nearby_locations( $lat, $lng, $distance = 50 ) {
    global $wpdb;
    
    $earth_radius = 3959;  // miles (use 6371 for kilometers)
    
    $sql = $wpdb->prepare(
        "SELECT ... ( %d * acos(...)) AS distance FROM ... HAVING distance < %s",
        $earth_radius,
        $lat,
        $lng,
        $lat,
        $distance
    );
    
    $nearbyLocations = $wpdb->get_results( $sql );
    return !empty($nearbyLocations) ? $nearbyLocations : '';
}
```

**JavaScript Implementation (if needed frontend-side):**
```javascript
function calculateDistance(lat1, lon1, lat2, lon2) {
    const R = 3959; // Earth's radius in miles
    const dLat = (lat2 - lat1) * Math.PI / 180;
    const dLon = (lon2 - lon1) * Math.PI / 180;
    const a = 
        Math.sin(dLat / 2) * Math.sin(dLat / 2) +
        Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
        Math.sin(dLon / 2) * Math.sin(dLon / 2);
    const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    return R * c;
}

// Usage
const dist = calculateDistance(37.54, -77.43, 37.55, -77.44);
console.log(`Distance: ${dist.toFixed(2)} miles`);
```

---

## Section 3: Complete Code Examples

### 3.1 Complete Autocomplete Integration

**HTML:**
```html
<div id="location-search-wrapper">
    <input 
        type="text" 
        id="location-filter-search" 
        placeholder="Enter a City, State or Zip Code"
        class="location-search-input"
    >
    <!-- Autocomplete will be rendered here by Algolia -->
</div>
```

**JavaScript Implementation:**
```javascript
// File: Create new file assets/js/modules/freshpaint-autocomplete.js

class FreshpaintAutocomplete {
    constructor(containerId, options = {}) {
        this.inputId = containerId;
        this.options = {
            maxResults: 5,
            countries: ['USA'],
            regions: null,  // null = all regions, ['VA', 'MD', 'DC'] = specific
            placeholder: 'Enter location...',
            onSelect: null,
            ...options
        };
        
        this.initialize();
    }
    
    initialize() {
        const { autocomplete } = window['@algolia/autocomplete-js'];
        if (!autocomplete) {
            console.error('Algolia autocomplete not loaded');
            return;
        }
        
        autocomplete({
            container: `#${this.inputId}`,
            placeholder: this.options.placeholder,
            
            getSources: ({ query }) => {
                if (!query || query.length < 2) return [];
                return [this.createSource(query)];
            }
        });
    }
    
    createSource(query) {
        return {
            sourceId: 'freshpaint',
            
            async getItems() {
                try {
                    const response = await fetch(
                        `https://freshpaint-hipaa-maps.com/v2/autocomplete?token=${localVars.freshpaintEnvironmentID}`,
                        {
                            method: 'POST',
                            headers: {
                                'Content-Type': 'application/json',
                                'Accept': 'application/json'
                            },
                            body: JSON.stringify({
                                QueryText: query,
                                MaxResults: this.options.maxResults,
                                Filter: {
                                    IncludeCountries: this.options.countries,
                                    ...(this.options.regions && {
                                        IncludeRegions: this.options.regions
                                    })
                                }
                            })
                        }
                    );
                    
                    const data = await response.json();
                    return data.ResultItems || [];
                } catch (error) {
                    console.error('Freshpaint autocomplete error:', error);
                    return [];
                }
            },
            
            getItemInputValue: ({ item }) => item.Title,
            
            templates: {
                item: ({ item, html }) => html`
                    <div class="autocomplete-item">
                        <div class="autocomplete-item-title">${item.Title}</div>
                        ${item.Address?.PostalCode ? html`
                            <div class="autocomplete-item-code">${item.Address.PostalCode}</div>
                        ` : ''}
                    </div>
                `,
            },
            
            onSelect: async ({ item }) => {
                document.activeElement?.blur();
                
                const place = await this.lookupPlace(item.PlaceId);
                
                if (this.options.onSelect) {
                    this.options.onSelect(place);
                }
            }
        };
    }
    
    async lookupPlace(placeId) {
        try {
            const response = await fetch(
                `https://freshpaint-hipaa-maps.com/v2/place/${placeId}?token=${localVars.freshpaintEnvironmentID}`,
                { headers: { 'Accept': 'application/json' } }
            );
            return await response.json();
        } catch (error) {
            console.error('Place lookup error:', error);
            return null;
        }
    }
}

// Usage:
document.addEventListener('DOMContentLoaded', () => {
    new FreshpaintAutocomplete('location-filter-search', {
        maxResults: 5,
        regions: ['VA', 'MD', 'DC'],
        onSelect: (place) => {
            console.log('Selected place:', place);
            if (place?.Position) {
                window.mapInstance.setCenter(place.Position[0], place.Position[1]);
            }
        }
    });
});
```

---

### 3.2 Complete Map Initialization

**HTML:**
```html
<div id="location-detail-map" class="location-map-box" 
     data-lattitude="37.5407" 
     data-longitude="-77.4743"></div>
```

**JavaScript:**
```javascript
// File: Create new file assets/js/modules/freshpaint-map.js

class FreshpaintMap {
    constructor(containerId, options = {}) {
        this.containerId = containerId;
        this.options = {
            zoom: 9,
            scrollZoom: false,
            dragPan: true,
            doubleClickZoom: false,
            markerImage: localVars?.markerImage,
            markerActiveImage: localVars?.markerActiveImage,
            ...options
        };
        
        this.map = null;
        this.markers = [];
        this.popup = null;
        
        this.initialize();
    }
    
    initialize() {
        if (typeof maplibregl === 'undefined') {
            console.error('MapLibre GL not loaded');
            return;
        }
        
        const container = document.getElementById(this.containerId);
        if (!container) return;
        
        const [lng, lat] = [
            parseFloat(container.dataset.longitude),
            parseFloat(container.dataset.lattitude)
        ];
        
        if (!this.isValidCoordinate(lat, lng)) {
            console.warn('Invalid coordinates for map');
            return;
        }
        
        this.createMap(lat, lng);
        this.addControls();
        this.setupPopup();
        this.addListeners();
    }
    
    createMap(lat, lng) {
        const styleURL = `https://freshpaint-hipaa-maps.com/${localVars.freshpaintEnvironmentID}/standard-light/style-descriptor`;
        
        this.map = new maplibregl.Map({
            container: this.containerId,
            style: styleURL,
            center: [lng, lat],
            zoom: this.options.zoom,
            scrollZoom: this.options.scrollZoom,
            dragPan: this.options.dragPan,
            doubleClickZoom: this.options.doubleClickZoom
        });
        
        this.map.on('load', () => this.addInitialMarker(lat, lng));
    }
    
    addInitialMarker(lat, lng) {
        const markerEl = this.createMarkerElement(this.options.markerImage);
        
        new maplibregl.Marker({ element: markerEl })
            .setLngLat([lng, lat])
            .addTo(this.map);
    }
    
    addControls() {
        this.map.addControl(new maplibregl.NavigationControl(), 'bottom-right');
        
        // Optional: Add fullscreen control
        if (maplibregl.FullscreenControl) {
            this.map.addControl(new maplibregl.FullscreenControl());
        }
    }
    
    setupPopup() {
        this.popup = new maplibregl.Popup({ 
            anchor: "bottom", 
            offset: 25 
        });
    }
    
    addListeners() {
        this.map.on('dragend', () => this.onMapMove());
        // Add marker click listeners if markers exist
    }
    
    addMarker(lat, lng, title, info = {}) {
        const markerEl = this.createMarkerElement(this.options.markerImage);
        
        const marker = new maplibregl.Marker({ element: markerEl })
            .setLngLat([lng, lat])
            .addTo(this.map);
        
        // Store marker data
        const markerData = { lat, lng, title, info };
        marker.properties = markerData;
        
        // Add click handler
        markerEl.addEventListener('click', () => {
            this.showPopup(marker, title, info);
        });
        
        this.markers.push(marker);
        return marker;
    }
    
    showPopup(marker, title, info) {
        const html = `
            <div class="map-popup">
                <h3>${title}</h3>
                <p>${info.address || ''}</p>
                <p><strong>${info.distance || ''}</strong></p>
                ${info.link ? `<a href="${info.link}">More Info</a>` : ''}
            </div>
        `;
        
        this.popup
            .setLngLat(marker.getLngLat())
            .setHTML(html)
            .addTo(this.map);
        
        // Highlight marker
        this.resetMarkers();
        marker.getElement().classList.add('active');
    }
    
    resetMarkers() {
        this.markers.forEach(marker => {
            marker.getElement().classList.remove('active');
        });
    }
    
    createMarkerElement(imageSrc) {
        const el = document.createElement('div');
        const img = document.createElement('img');
        img.src = imageSrc;
        img.width = 40;
        img.height = 40;
        el.appendChild(img);
        el.style.cursor = 'pointer';
        el.className = 'map-marker';
        return el;
    }
    
    isValidCoordinate(lat, lng) {
        return Number.isFinite(lat) && Number.isFinite(lng) &&
               lat >= -90 && lat <= 90 &&
               lng >= -180 && lng <= 180;
    }
    
    setCenter(lat, lng, zoom = null) {
        if (!this.isValidCoordinate(lat, lng)) return;
        this.map.easeTo({
            center: [lng, lat],
            zoom: zoom || this.options.zoom,
            duration: 400
        });
    }
    
    onMapMove() {
        console.log('Map moved');
        // Trigger location search based on new bounds if needed
    }
}

// Usage:
document.addEventListener('DOMContentLoaded', () => {
    window.mapInstance = new FreshpaintMap('location-detail-map', {
        zoom: 12,
        markerImage: localVars.markerImage
    });
    
    // Add markers
    window.mapInstance.addMarker(
        37.5407, -77.4743,
        'Smile Doctors - Richmond',
        {
            address: '123 Main St, Richmond, VA 23219',
            distance: '2.5 miles',
            link: '/location/richmond/'
        }
    );
});
```

---

### 3.3 Backend AJAX Handler Template

**File: New file - includes/ajax-location-search.php**

```php
<?php

/**
 * Freshpaint Location Search AJAX Handler
 * 
 * @param float $lat User latitude
 * @param float $lng User longitude
 * @param int $distance Search radius in miles
 * @param string $search_query Optional: search term
 */
function freshpaint_location_search_ajax() {
    
    // Verify AJAX request
    check_ajax_referer('location_search_nonce', 'security');
    
    // Sanitize input
    $lat = isset($_POST['lat']) ? floatval($_POST['lat']) : null;
    $lng = isset($_POST['lng']) ? floatval($_POST['lng']) : null;
    $distance = isset($_POST['distance']) ? intval($_POST['distance']) : 50;
    $search_query = isset($_POST['query']) ? sanitize_text_field($_POST['query']) : '';
    
    // Validate coordinates
    if (!$this->validate_coordinates($lat, $lng)) {
        wp_send_json_error([
            'message' => 'Invalid coordinates provided'
        ]);
    }
    
    // If search query provided, geocode it first
    if ($search_query) {
        $geocoded = $this->geocode_address($search_query);
        if ($geocoded) {
            $lat = $geocoded['lat'];
            $lng = $geocoded['lng'];
        } else {
            wp_send_json_error([
                'message' => 'Address not found'
            ]);
        }
    }
    
    // Get reverse geocoding data
    $postal_code = $this->reverse_geocode($lat, $lng);
    
    // Find nearby locations
    $nearby_locations = smiledoctors_get_nearby_locations($lat, $lng, $distance);
    
    if (empty($nearby_locations)) {
        wp_send_json_error([
            'message' => 'No locations found in this area'
        ]);
    }
    
    // Format response
    $locations_data = [];
    foreach ($nearby_locations as $location) {
        $locations_data[] = [
            'id' => $location->ID,
            'title' => $location->post_title,
            'lat' => floatval($location->locLat),
            'lng' => floatval($location->locLong),
            'distance' => floatval($location->distance),
            'url' => get_permalink($location->ID),
            'zip' => get_field('postal_code', $location->ID),
            'phone' => get_field('phone', $location->ID)
        ];
    }
    
    wp_send_json_success([
        'locations' => $locations_data,
        'count' => count($locations_data),
        'search_lat' => $lat,
        'search_lng' => $lng,
        'postal_code' => $postal_code
    ]);
}

add_action('wp_ajax_nopriv_freshpaint_location_search', 'freshpaint_location_search_ajax');
add_action('wp_ajax_freshpaint_location_search', 'freshpaint_location_search_ajax');

/**
 * Validate coordinates are within valid lat/lng bounds
 */
function validate_coordinates($lat, $lng) {
    return is_numeric($lat) && is_numeric($lng) &&
           $lat >= -90 && $lat <= 90 &&
           $lng >= -180 && $lng <= 180;
}

/**
 * Geocode an address using Freshpaint API
 */
function geocode_address($address) {
    $freshpaint_token = get_field('freshpaint_environment_id', 'option');
    
    if (empty($freshpaint_token)) {
        return false;
    }
    
    $response = wp_remote_post(
        "https://freshpaint-hipaa-maps.com/v2/geocode?token={$freshpaint_token}",
        [
            'headers' => [
                'Content-Type' => 'application/json',
                'Accept' => 'application/json'
            ],
            'body' => wp_json_encode([
                'QueryText' => $address,
                'MaxResults' => 1
            ]),
            'timeout' => 10
        ]
    );
    
    if (is_wp_error($response)) {
        error_log('Freshpaint Geocode Error: ' . $response->get_error_message());
        return false;
    }
    
    $body = wp_remote_retrieve_body($response);
    $data = json_decode($body, true);
    
    if (!empty($data['ResultItems'][0]['Position'])) {
        return [
            'lat' => (float)$data['ResultItems'][0]['Position'][1],
            'lng' => (float)$data['ResultItems'][0]['Position'][0]
        ];
    }
    
    return false;
}

/**
 * Reverse geocode coordinates to get postal code
 */
function reverse_geocode($lat, $lng) {
    $freshpaint_token = get_field('freshpaint_environment_id', 'option');
    
    if (empty($freshpaint_token)) {
        return '';
    }
    
    $response = wp_remote_post(
        "https://freshpaint-hipaa-maps.com/v2/reverseGeocode?token={$freshpaint_token}",
        [
            'headers' => [
                'Content-Type' => 'application/json',
                'Accept' => 'application/json'
            ],
            'body' => wp_json_encode([
                'Position' => [(float)$lng, (float)$lat]
            ]),
            'timeout' => 10
        ]
    );
    
    if (is_wp_error($response)) {
        error_log('Freshpaint Reverse Geocode Error: ' . $response->get_error_message());
        return '';
    }
    
    $body = wp_remote_retrieve_body($response);
    $data = json_decode($body);
    
    if (!empty($data->Items[0]->Address->PostalCode)) {
        return sanitize_text_field($data->Items[0]->Address->PostalCode);
    }
    
    return '';
}
?>
```

---

## Section 4: Migration Checklist

### Removing Google Maps References

**Step 1: Check for Google Maps Code**
```bash
grep -r "google" wp-content/themes/smiledoctors/ \
  --include="*.php" --include="*.js" --include="*.css" | \
  grep -v "smartbanner" | \
  grep -v "play.google" | \
  grep -v "recaptcha"
```

**Step 2: Files to Clean (if not already done)**
- [ ] [includes/scripts.php](includes/scripts.php#L85-L86) - Remove Google Maps API script registration
- [ ] [assets/js/patient-login.js](assets/js/patient-login.js) - Remove "Equivalent of google load listener" comment if outdated
- [ ] Check for any `google.maps` references in JavaScript

**Step 3: Direction Links Migration**

**Current (uses Google Maps):**
```html
<a href="http://maps.google.com/?q=<?php echo $address; ?>" target="_blank">
    <img src="direction-icon.svg" alt="Direction"> Direction
</a>
```

**Option A: Apple Maps (recommended if Apple friendly)**
```html
<a href="http://maps.apple.com/?q=<?php echo $address; ?>" target="_blank">
    <img src="direction-icon.svg" alt="Direction"> Direction
</a>
```

**Option B: Link to location detail page (with embedded Freshpaint map)**
```html
<a href="<?php echo get_permalink($location_id); ?>#map" target="_blank">
    <img src="direction-icon.svg" alt="Direction"> View Map
</a>
```

**Option C: Use native device maps (if web app)**
```html
<a href="geo:<?php echo $latitude; ?>,<?php echo $longitude; ?>" target="_blank">
    <img src="direction-icon.svg" alt="Direction"> Direction
</a>
```

---

## Section 5: Common Issues & Solutions

### Issue: "Coordinate Order Confusion"
**Problem:** Mixing up [lat, lng] vs [lng, lat]

**Solution:**
```javascript
// ❌ WRONG
map.setCenter([37.5407, -77.4743]);  // [lat, lng] - Freshpaint order

// ✅ CORRECT
map.setCenter([-77.4743, 37.5407]);  // [lng, lat] - MapLibre order

// ✅ HELPER FUNCTION
function freshpaintToMaplibre(position) {
    return {
        lng: position[0],  // longitude (Freshpaint Position[0])
        lat: position[1],  // latitude (Freshpaint Position[1])
        coords: [position[0], position[1]]  // [lng, lat] for MapLibre
    };
}
```

### Issue: "Autocomplete Updates Not Appearing"
**Problem:** DOM not waiting for Algolia to initialize

**Solution:**
```javascript
// ❌ WRONG - Algolia might not be loaded yet
document.getElementById('search').addEventListener('input', handler);

// ✅ CORRECT - Wait for Algolia
document.addEventListener('DOMContentLoaded', () => {
    // Wait for Algolia to render the autocomplete
    setTimeout(() => {
        const aaInput = document.querySelector('.aa-Input');
        if (aaInput) {
            aaInput.addEventListener('input', handler);
        }
    }, 500);
});
```

### Issue: "Map Not Showing in Mobile"
**Problem:** Container height not set

**Solution:**
```css
/* ❌ PROBLEM: No height */
.location-map {
    width: 100%;
}

/* ✅ SOLUTION: Set explicit height */
.location-map {
    width: 100%;
    height: 400px;
}

/* ✅ RESPONSIVE HEIGHT */
.location-map {
    width: 100%;
    height: 80vh;
    max-height: 600px;
}

@media (max-width: 768px) {
    .location-map {
        height: 50vh;
        max-height: 400px;
    }
}
```

### Issue: "Markers Not Clickable"
**Problem:** Z-index or event handler issues

**Solution:**
```javascript
// ✅ Ensure marker element is clickable
function createMarkerElement(imageSrc) {
    const el = document.createElement('div');
    el.style.cursor = 'pointer';  // Make it obvious it's clickable
    el.style.zIndex = '100';       // Ensure it's above map
    el.className = 'map-marker';
    
    const img = document.createElement('img');
    img.src = imageSrc;
    img.style.pointerEvents = 'none';  // Let clicks pass through to container
    el.appendChild(img);
    
    return el;
}
```

### Issue: "Reverse Geocode Timeout"
**Problem:** Slow API response

**Solution:**
```php
// ✅ Add timeout and retry logic
function reverse_geocode_with_retry($lat, $lng, $max_retries = 3) {
    for ($attempt = 1; $attempt <= $max_retries; $attempt++) {
        $response = wp_remote_post(
            "https://freshpaint-hipaa-maps.com/v2/reverseGeocode?token={$token}",
            [
                'timeout' => 20 + ($attempt * 5),  // Increase timeout on retry
                'body' => wp_json_encode([
                    'Position' => [(float)$lng, (float)$lat]
                ])
            ]
        );
        
        if (!is_wp_error($response)) {
            return wp_remote_retrieve_body($response);
        }
        
        if ($attempt < $max_retries) {
            sleep(1);  // Wait before retrying
        }
    }
    
    return null;
}
```

---

## Section 6: Performance Optimization

### Lazy Load Maps
```javascript
// Only initialize map when needed
const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting && !window.mapInitialized) {
            initFreshpaintMap();
            window.mapInitialized = true;
            observer.unobserve(entry.target);
        }
    });
});

observer.observe(document.getElementById('locationmap'));
```

### Cache Autocomplete Results
```javascript
const autocompleteCache = new Map();

async function getCachedAutocomplete(query) {
    if (autocompleteCache.has(query)) {
        return autocompleteCache.get(query);
    }
    
    const results = await fetchFreshpaintAutocomplete(query);
    autocompleteCache.set(query, results);
    
    // Limit cache size to 50 entries
    if (autocompleteCache.size > 50) {
        const firstKey = autocompleteCache.keys().next().value;
        autocompleteCache.delete(firstKey);
    }
    
    return results;
}
```

### Cluster Markers for Large Result Sets
```javascript
function clusterMarkers(markers, clusterDistance = 50) {
    // Use MapLibre Cluster functionality or 3rd-party library
    // Example: npm install maplibre-gl-cluster
    
    // Implementation would depend on library choice
}
```

---

**Document Version:** 1.0  
**Technical Level:** Intermediate to Advanced  
**For Integration:** Developers  
**Last Updated:** February 24, 2026
