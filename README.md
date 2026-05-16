# SMS Service 2.0

A FastAPI-based microservice for sending SMS messages, making calls, and managing email communications using Twilio integration.

## Features

- **SMS Messaging**: Send SMS messages to phone numbers
- **Voice Calls**: Make automated calls using Twilio TwiML
- **Email Service**: Send templated emails with password reset and welcome email templates
- **Configuration Management**: Environment-based configuration for easy deployment

## Project Structure

```
app/
├── __init__.py
├── main.py                 # FastAPI application entry point
├── config/
│   ├── __init__.py
│   ├── emailConfig.py     # Email configuration
│   └── settings.py        # Application settings
├── model/
│   └── sms_model.py       # Pydantic models for SMS, calls, and email requests
├── routes/
│   ├── __init__.py
│   ├── calls.py           # Call endpoints
│   ├── email.py           # Email endpoints
│   └── sms.py             # SMS endpoints
├── services/
│   ├── __init__.py
│   ├── email_service.py   # Email business logic
│   ├── sms_service.py     # SMS business logic
│   └── twilio_service.py  # Twilio integration
└── templates/
    ├── password_reset_email.html
    ├── welcome_email.html
    └── sms_templates.py
```

## Requirements

- Python 3.8+
- FastAPI
- Pydantic
- Twilio SDK
- python-dotenv

## Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/suryaprakash08100/sms_service.git
   cd sms_service
   ```

2. **Create virtual environment:**

   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

Create a `.env` file in the root directory with the following variables:

```env
# Twilio Configuration
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number

# Email Configuration
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SENDER_EMAIL=your_email@gmail.com
SENDER_PASSWORD=your_app_password

# Application Configuration
DEBUG=false
HOST=0.0.0.0
PORT=8000
```

## Running the Application

Start the development server:

```bash
python -m uvicorn app.main:app --reload
```

The API will be available at `http://localhost:8000`

### API Documentation

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## API Endpoints

### SMS Endpoints

**POST /sms/send**
Send an SMS message

Request body:

```json
{
  "to_number": "+1234567890",
  "message_body": "Your message here",
  "name": "John Doe"
}
```

### Call Endpoints

**POST /calls/make**
Make a voice call

Request body:

```json
{
  "to_number": "+1234567890",
  "twiml_url": "https://example.com/twiml"
}
```

### Email Endpoints

**POST /email/send**
Send an email

Request body:

```json
{
  "to_email": "user@example.com",
  "subject": "Welcome",
  "context": {
    "name": "John",
    "reset_link": "https://example.com/reset"
  }
}
```

## Environment Variables

See `.env.example` for all available configuration options.

## Testing

Run tests (if available):

```bash
pytest
```

## Deployment

### Docker

Build and run with Docker:

```bash
docker build -t sms-service .
docker run -p 8000:8000 --env-file .env sms-service
```

### Production

For production deployment:

- Set `DEBUG=false`
- Use environment variables instead of `.env` files
- Set up proper logging
- Configure CORS if needed
- Use a production ASGI server like Gunicorn

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues, questions, or suggestions, please open an issue on GitHub or contact the maintainer.

## Author

[Your Name/Organization]

## Changelog

### Version 2.0

- Initial release of SMS Service 2.0
- Integrated Twilio for SMS and call functionality
- Added email templates for password reset and welcome emails
