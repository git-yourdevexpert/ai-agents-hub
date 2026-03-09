---
description: Workflow for synchronizing SDDOTCOM API Locations and Doctors
---

This workflow defines the steps to manually or programmatically synchronize the SDDOTCOM API locations and doctors into the WordPress theme.

## Fetch All Locations
1. Initialize the `SMAPIS` class (`$SMAPIS = new SMAPIS();`).
2. Call `$SMAPIS->get_all_locations()`. This method performs a `wp_remote_get` request to the SDDOTCOM locations API endpoint (configured in ACF options `locations_api_url` or defaulting to `https://api-uat.smiledoctors.com/sddotcom/locations`) using the OCP APIM Subscription key.
3. The method returns an array of location objects.

## Add/Update Location
1. Iterate through the array of locations fetched from the API.
2. For each `$location` object:
   - Check if a location post already exists in WordPress by looking up the `location_id` ACF field or checking mapped posts in the `smiledoctors-static-locations-mapped` option.
   - Use `smiledoctors_check_post_exist($location_id, 'locations')` to verify the post exists.
3. **Update Location (If Exists)**:
   - Call `$SMAPIS->update_location($location, $location_id)`.
   - This method updates the WordPress post status (to `publish` if `$location->active` and `websiteEnabled` are true, else `draft`), updates the post title, and updates all relevant ACF fields (`office_url_name`, `address_1`, `address_2`, `latitude`, `longitude`, `phone`, etc.).
   - It also assigns geographical taxonomy terms (`state_city` / `city`).
4. **Add Location (If Not Exists)**:
   - Call `$SMAPIS->add_location($location)`.
   - This method creates a new `locations` custom post type entry using `wp_insert_post()`. First, it sets the content from a template file. It sets the status according to `active` and `websiteEnabled`.
   - Fields are updated using `update_field()`, taxonomy terms are set, and the mapping array is updated.
5. In both cases (Add or Update), call `$SMAPIS->add_doctors_by_location_id($location_id)` if there are linked doctors to assign.

## Fetch All Doctors
1. Initialize the `SMAPIS` class (`$SMAPIS = new SMAPIS();`).
2. Call `$SMAPIS->get_all_doctors()`. This method performs a `wp_remote_get` request to the SDDOTCOM doctors API endpoint (configured in ACF options `doctors_api_url` or defaulting to `https://api-uat.smiledoctors.com/sddotcom/doctors`).
3. Iterate through the array of `$doctor` objects returned.
4. For each `$doctor`:
   - Check if the doctor already exists by doing an ACF meta query for `doctor_id` matching `$doctor->id`.
   - Use `smiledoctors_check_post_exist($doctor_id, 'doctors')` to ensure the post is still valid.
5. **Update Doctor (If Exists)**:
   - Call `$SMAPIS->update_doctor($doctor, $doctor_id)`.
   - Update details such as name, status, bio, credentials, etc. using `update_field()`.
6. **Add Doctor (If Not Exists)**:
   - Call `$SMAPIS->add_doctor($doctor)`.
   - Creates a new `doctors` custom post type using `wp_insert_post()`.
   - Saves their API ID to `doctor_id`, maps all relevant ACF fields, and updates the image via `$SMAPIS->setDoctorFeaturedImage()`.

_Note: This workflow replicates the automated WP-Cron functionality implemented in `includes/cron.php` (`run_cron_to_import_sddotcom_locations` and `run_cron_to_import_sddotcom_doctors`)._
