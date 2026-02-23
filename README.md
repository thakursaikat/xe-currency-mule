# XE Currency Integration (Mule)

This project provides a MuleSoft Mule integration that fetches currency data from XE.com, validates it, and routes it to SFTP and email endpoints based on validation results.

## Project Structure

- `src/main/mule/global.xml` - Global connector configurations (HTTP, SFTP, SMTP)
- `src/main/mule/currency-flow.xml` - Main integration flow
- `src/main/resources/mule-app.properties` - Runtime configuration (SMTP, retry settings)
- `src/test/mule/currency-flow-test-suite.xml` - MUnit test suite
- `pom.xml` - Maven project configuration

## Features

1. **HTTP Endpoint**: GET `/api/{version}/currency` with Basic Auth
   - Username: `currency-integration-user`
   - Password: `x1@3421`

2. **Retry Logic**: Calls XE.com upstream with automatic retry
   - Max retries: 5 (configurable via `retry.count`)
   - Delay: 30 seconds between retries (configurable via `retry.delay`)

3. **Data Validation**: Checks for presence of "Dirhams" in the CSV response

4. **Success Path** (if "Dirhams" found):
   - Uploads CSV to SFTP: `ebs-london.channel4.co.uk:/interface/FTP/LONDON/CURR/in/<YYYYMMDDHHMISS>_Currency.csv`
   - Sends success email to `sthakur@channel4.co.uk`

5. **Failure Path** (if "Dirhams" not found):
   - Sends failure email to `sthakur@channel4.co.uk`

6. **Error Handling**: Upstream errors are caught and returned with HTTP status code and error message

## Configuration

Update `src/main/resources/mule-app.properties` with your environment settings:

```properties
smtp.host=smtp.channel4.co.uk
smtp.port=25
smtp.username=your-smtp-user
smtp.password=your-smtp-password
retry.count=5
retry.delay=30000
```

## Running the Application

### Anypoint Studio
1. Import the project into Anypoint Studio
2. Run the Mule application

### Local Test
```bash
curl -u currency-integration-user:x1@3421 "http://localhost:8081/api/v1/currency"
```

## Testing

Run MUnit tests in Anypoint Studio:
- Right-click `src/test/mule/currency-flow-test-suite.xml`
- Select "Run as MUnit Test"

Or via Maven:
```bash
mvn test
```

The test properties file (`src/test/resources/mule-app.properties`) overrides retry settings for faster execution.

## Dependencies

- Mule 4.x
- HTTP Connector
- SFTP Connector
- Email Connector
- DataWeave for CSV parsing

## Author

Generated for XE Currency Integration training exercise
