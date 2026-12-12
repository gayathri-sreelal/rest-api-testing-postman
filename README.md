# REST API Testing & Automation (Postman + Newman)

Automated REST API test suite built in **Postman** targeting the public [Restful-Booker](https://restful-booker.herokuapp.com) booking API. Covers authentication token chaining, full CRUD verification, schema/type validation, response time assertions, and negative testing.

## Test Coverage
1. **Health Check (`GET /ping`)** — Confirms service availability (`201 Created` / response time `< 2000ms`).
2. **Auth Token Generation (`POST /auth`)** — Extracts auth `token` dynamically into an environment variable.
3. **Create Booking (`POST /booking`)** — Validates `200 OK`, non-null `bookingid`, payload field equality, and stores `bookingId`.
4. **Get Booking (`GET /booking/:id`)** — Verifies persisted record fields, JSON types, and headers.
5. **Update Booking (`PUT /booking/:id`)** — Uses chained cookie token to update booking and verify updated values.
6. **Negative Test (`GET /booking/999999999`)** — Asserts proper `404 Not Found` handling for non-existent IDs.
7. **Delete Booking (`DELETE /booking/:id`)** — Cleans up created test record and confirms `201 Created`.

## How to Run
### Postman Desktop / Web
1. Import `restful_booker_collection.json` and `environment.json` into Postman.
2. Select **Restful Booker Environment** and run **Collection Runner**.

### CLI with Newman
```bash
npm install -g newman
newman run restful_booker_collection.json -e environment.json
```
