# WEB 250 — asgn13: Bird photographs from an API

## Project Overview

This project builds on Assignment 12 by integrating the
iNaturalist API to display bird photographs on individual
bird detail pages.

Bird and Member CRUD, PDO, Composer, session login,
personalized navigation, and role-based permissions remain
in place. Only public/bird.php calls the API.

No new database columns or paid services are required.

## Setup

1. Place the asgn13 folder inside web250 under the
   MAMP or XAMPP document root.

2. Start Apache and MySQL and open the project in VS Code.

3. Run composer install inside the asgn13 folder.

4. Copy .env.example to .env or reuse the working
   Assignment 12 environment settings. Configure the
   database connection and set BIRD_API_ENABLED=true.

5. Use the existing compatible birds and members database.
   The sql/reference_schema.sql file is available as a
   reference for new databases.

6. Make sure PHP has curl, pdo_mysql, and json enabled.

7. Make sure private/photo_cache/ exists and is writable
   by PHP.

8. Open the application using the local URL listed below.

9. Sign in using an existing member or administrator
   account. The session name is WEB250_ASGN13.

Never commit real .env files, passwords, vendor files,
or generated cache contents to GitHub.

## Safe Deployment

The application was deployed to Bluehost under
public_html/web250/asgn13/.

Composer dependencies were installed locally and the
vendor folder was transferred to Bluehost.

The hosted .env file was configured separately using
the existing hosted database settings.

The supplied .htaccess restrictions were retained to
protect private files, SQL files, and environment settings.

Direct browser requests to the private directory and
SQL reference file returned 403 Forbidden.

The production server successfully connected to
iNaturalist through HTTPS without disabling TLS verification.

Sandbox folders and instructor materials are not part
of the deployed application.

## API Design

The application sends a GET request to iNaturalist
using the scientific name of a bird.

The request uses a small result limit and checks for
an exact scientific name match. Only CC0 and CC BY
photographs from the approved open-data domain are accepted.

Photographs include photographer attribution, license
information, and a link to the original photo source.

The application stores photo metadata in a private
file cache.

Cache durations:

- Successful result: 24 hours
- No suitable photograph: 15 minutes
- Network failure: 1 minute

A shared lock and one-second gate limit API requests.

The API is only called from individual bird detail
pages, not from the directory or navigation.

If a photograph is unavailable, the normal bird
information remains visible.

## Student README Questions

### 1. Why use scientific names and http_build_query()

instead of concatenating raw input?

Scientific names help identify the correct bird species
because common names can vary. The http_build_query()
function properly encodes spaces and special characters
so the API receives a valid request.

### 2. What does json_decode($body, true) do, and why

is results a nested array?

It converts the JSON response into PHP associative
arrays. The results array is nested because each
observation contains additional information, including
the species and its photographs.

### 3. Why check the photo license rather than the

observation license?

An observation and its photographs can have different
licenses. Checking the photo license makes sure we have
permission to display the actual photograph. This
assignment only accepts CC0 and CC BY photographs.

### 4. Why use a separate API service and a cache?

What is the difference between api and cache on screen?

A separate API service keeps the code organized and
separates API requests from the database and HTML.

The cache helps improve performance and prevents
unnecessary requests to iNaturalist.

When the page displays "api," the information came
from a new API request. When it displays "cache,"
previously saved photo information was used.

### 5. What happens when the external service fails?

How did you test that without breaking login or CRUD?

If the API is unavailable, the page displays a message
instead of a photograph while keeping the bird
information visible.

I tested the fallback by temporarily setting
BIRD_API_ENABLED=false in the .env file.

I tested this locally and on Bluehost. I also checked
visitor, member, and administrator permissions to make
sure the existing functionality was not affected.

After testing, I re-enabled the API in both environments.

## Test Notes

### Local Environment

- MAMP
- PHP 8.2.0
- Apache port: 8888
- cURL enabled
- PDO MySQL enabled
- JSON enabled
- Cache folders writable
- Database contains 9 bird records

### Offline API Testing

All seven offline fixture checks passed:

- Encoded, bounded API request
- Skip wrong species and restricted photo
- Select medium image URL
- Preserve photo credit and source
- Wrong name returns null
- Empty results return null
- Reject untrusted URL

### Local Live API Testing

#### Northern Cardinal

- Scientific name: Cardinalis cardinalis
- Photographer: Sandy Wolkenberg
- License: CC-BY
- Source: https://www.inaturalist.org/photos/772495188
- Initial result: api
- Result after refreshing: cache
- Photograph visible and matches the species

#### American Robin

- Scientific name: Turdus migratorius
- Photographer: Hannah Hickli
- License: CC-BY
- Source: https://www.inaturalist.org/photos/772453147
- Initial result: api
- Photograph visible and matches the species

Both species successfully returned photographs,
attribution, license information, and source links.

### Local Fallback Testing

I temporarily disabled the API and refreshed the
American Robin detail page.

The following message appeared:

"Photograph temporarily unavailable.
Bird information is still available."

The API was re-enabled and the photographs were
visible again.

Result: Passed.

### Hosted API Testing

The Bluehost database contains 10 bird records.

The Northern Cardinal and American Robin pages
successfully displayed cached photographs.

I also tested a new API request using the Blue Jay.

#### Blue Jay

- Scientific name: Cyanocitta cristata
- Photographer: Dan Vickers
- License: CC-BY
- Source: https://www.inaturalist.org/photos/772458972
- Initial result: api
- Result after refreshing: cache
- Photograph visible and matches the species

The live API request and cache worked successfully
on Bluehost.

Result: Passed.

### Hosted Fallback Testing

I temporarily disabled the API on Bluehost and
refreshed the Blue Jay detail page.

The photograph unavailable message appeared while
the bird's scientific name, family, habitat, season,
and description remained visible.

I re-enabled the API and confirmed that the
photographs were visible again.

Result: Passed.

### Visitor Permissions

Tested locally and on Bluehost.

- Bird directory and detail pages accessible.
- Photographs visible without logging in.
- Create, Update, and Delete links hidden.
- Direct bird edit access returned 403.
- Direct administrator page access returned 403.

Result: Passed.

### Member Permissions

Tested locally and on Bluehost.

- Login successful.
- Personalized Logout navigation displayed.
- Create, Update, and Delete links available.
- Manage Members access returned 403.

Result: Passed.

### Administrator Permissions

Tested locally and on Bluehost.

- Administrator login successful.
- Personalized Logout navigation displayed.
- Manage Members accessible.
- Bird update page accessible.
- Logout successful.

No database records were modified during these
permission tests.

Result: Passed.

### Deployment Security Testing

- Private directory: 403 Forbidden.
- SQL reference file: 403 Forbidden.
- HTTPS API connection: Successful.
- Hosted cache functionality: Successful.
- Real .env file was not requested through the browser.

Result: Passed for the tested routes.

### Final Verification

The API is enabled in both the local and hosted
environments.

Photographs, photographer credits, licenses, source
links, and cached photo information are visible.

The application was successfully tested locally
and on Bluehost.

## Project URLs

### Local Application

Homepage:
http://localhost:8888/web250/asgn13/public/index.php

Bird Directory:
http://localhost:8888/web250/asgn13/public/birds.php

### Hosted Application

Homepage:
https://yshawamreh.com/web250/asgn13/public/index.php

Bird Directory:
https://yshawamreh.com/web250/asgn13/public/birds.php

### GitHub Repository

https://github.com/yasminshawamreh/web250-database-driven-websites/tree/main/asgn13
