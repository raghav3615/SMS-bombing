# SMS Bomber- Prank with friends
This is a script for sending a large number of SMS messages to a specific phone number. It is intended for educational purposes and for pranking friends *with their consent*.

**⚠️ Legal Disclaimer ⚠️**
Misuse of this tool can be considered harassment and may have serious legal consequences. The developers are not responsible for any misuse. Use it responsibly and at your own risk.

## Features
- Sends a high volume of SMS messages to a target number.
- Utilizes multiple APIs for message delivery.
- Simple command-line interface.

## How it Works
The script leverages publicly available APIs from various online services that send SMS for purposes like OTP verification or notifications. It cycles through these APIs to send messages to the target phone number.

## Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/SMS-bombing.git
    cd SMS-bombing
    ```

2.  **Install the required dependencies:**
    It's recommended to use a virtual environment.
    ```bash
    pip install -r requirements.txt
    ```

## Running the Script

Execute the script from your terminal using the following command:

```bash
python bomber.py --number <target_phone_number> --count <number_of_messages>
```

-   `--number`: The 10-digit target phone number (without the country code).
-   `--count`: The number of SMS messages to send.

### Example
```bash
python bomber.py --number 1234567890 --count 50
```
