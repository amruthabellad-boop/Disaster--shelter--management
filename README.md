# FloodSafe SOS Backend

A Java 17 + Spring Boot REST API for creating, viewing and updating SOS alerts.

## Requirements
- Java JDK 17 or later
- Maven 3.6+ (or use the Maven wrapper if you add one)
- Internet access on the first build so Maven can download dependencies

## Run on Windows 11
1. Extract this ZIP.
2. Open the `FloodSafe_SOS_Backend` folder in VS Code or IntelliJ.
3. Open Terminal in that folder (the folder containing `pom.xml`).
4. Check Java: `java -version`
5. Check Maven: `mvn -version`
6. Start the server: `mvn spring-boot:run`
7. Wait for `Started SosBackendApplication`.
8. Open `http://localhost:8080/api/sos/health`

## API examples

### Create an SOS alert
POST `http://localhost:8080/api/sos`
Header: `Content-Type: application/json`

Body:
```json
{
  "citizenName": "Demo Citizen",
  "phoneNumber": "9876543210",
  "latitude": 15.4167,
  "longitude": 75.6167,
  "message": "Flood water entering the house. Need assistance."
}
```
Latitude and longitude are optional, but provide both or neither.

### View all alerts
GET `http://localhost:8080/api/sos`

### Filter active alerts
GET `http://localhost:8080/api/sos?status=ACTIVE`

### View one alert
GET `http://localhost:8080/api/sos/1`

### Update alert status
PATCH `http://localhost:8080/api/sos/1/status`
Header: `Content-Type: application/json`

Body:
```json
{
  "status": "ACKNOWLEDGED"
}
```
Allowed statuses: `ACTIVE`, `ACKNOWLEDGED`, `RESOLVED`, `CANCELLED`.

## Test with PowerShell
After starting the server, open a second PowerShell window and run:

```powershell
$body = @{
  citizenName = "Demo Citizen"
  phoneNumber = "9876543210"
  latitude = 15.4167
  longitude = 75.6167
  message = "Demo SOS: flood water entering the house"
} | ConvertTo-Json

Invoke-RestMethod -Method Post -Uri "http://localhost:8080/api/sos" -ContentType "application/json" -Body $body
Invoke-RestMethod -Uri "http://localhost:8080/api/sos"
```

## Important safety limitation
This is a working local prototype API: it stores SOS reports and lets an operator view and update their status. It does **not** send SMS, call emergency services, notify police, or guarantee that help is dispatched. Do not use it as a real emergency service. For real emergencies in India, call 112 directly. Before any real deployment, add authenticated admin access, secure transport (HTTPS), consent-based location handling, abuse protection, monitoring, and a tested notification/dispatch integration.
