# whereU

A sophisticated social engineering tool that creates a Google Maps-like interface to track user locations during security assessments and phishing engagements.

## Disclaimer

This tool is designed for **educational purposes** and **authorized security testing only**. The authors are not responsible for any misuse of this tool. Always ensure you have proper authorization before using this tool on any system or network.

## Features

- **Google Maps-like Interface**: Professional-looking map interface that mimics Google Maps
- **Real-time Location Tracking**: Automatically captures and logs user GPS coordinates
- **Serveo Integration**: Uses Serveo for remote port forwarding and hosting
- **Responsive Design**: Modern, mobile-friendly interface
- **Stealth Operation**: Appears as a legitimate mapping service
- **Apache2 Web Server**: Serves the phishing page locally
- **Log Monitoring**: Real-time access log monitoring

## Installation

### Prerequisites

Before running the tool, ensure you have the following installed:

```bash
# Update package list
sudo apt-get update

# Install required dependencies
sudo apt-get install apache2 xterm openssh-client
```

### Quick Setup

1. **Clone the repository**:
   ```bash
git clone https://github.com/yasohm/whereU.git
cd whereU
   ```

2. **Make the script executable**:
   ```bash
   chmod +x whereU.sh
   ```

3. **Run the tool** (requires root privileges):
   ```bash
   sudo ./whereU.sh
   ```

## Usage

### Step-by-Step Guide

1. **Launch the tool**:
   ```bash
   sudo ./whereU.sh
   ```

2. **Wait for Serveo connection**: The tool will automatically establish a connection to Serveo.net

3. **Enter the Serveo URL**: When prompted, enter the URL provided by Serveo (e.g., `https://abc123.serveo.net`)

4. **Access the phishing page**: The tool will create a Google Maps-like interface accessible via the Serveo URL

5. **Monitor logs**: The tool will display real-time access logs showing captured locations

### Example Output

```
███████████████████████████████████████████████████████
█▌██╗    ██╗██╗  ██╗███████╗██████╗ ███████╗██╗   ██╗▐█
█▌██║    ██║██║  ██║██╔════╝██╔══██╗██╔════╝██║   ██║▐█
█▌██║ █╗ ██║███████║█████╗  ██████╔╝█████╗  ██║   ██║▐█
█▌██║███╗██║██╔══██║██╔══╝  ██╔══██╗██╔══╝  ██║   ██║▐█
█▌╚███╔███╔╝██║  ██║███████╗██║  ██║███████╗╚██████╔╝▐█
█▌ ╚══╝╚══╝ ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝╚══════╝ ╚═════╝ ▐█
█▌                                                   ▐█
█▌██████╗ ██╗   ██╗     ██████╗ ██╗  ██╗███╗   ███╗  ▐█
█▌██╔══██╗╚██╗ ██╔╝    ██╔═══██╗██║  ██║████╗ ████║  ▐█
█▌██████╔╝ ╚████╔╝     ██║   ██║███████║██╔████╔██║  ▐█
█▌██╔══██╗  ╚██╔╝      ██║   ██║██╔══██║██║╚██╔╝██║  ▐█
█▌██████╔╝   ██║       ╚██████╔╝██║  ██║██║ ╚═╝ ██║  ▐█
█▌╚═════╝    ╚═╝        ╚═════╝ ╚═╝  ╚═╝╚═╝     ╚═╝  ▐█
███████████████████████████████████████████████████████

[+] Author: yassin benhaida
[+] github:  @yasohm
[+] Description: This tool uses Serveo to find the exact location of the user during social engineering or phishing engagements.
```

## Technical Details

### Architecture

- **Frontend**: HTML5, CSS3, JavaScript with jQuery
- **Backend**: Apache2 web server
- **Tunneling**: Serveo.net for remote access
- **Location API**: HTML5 Geolocation API
- **Logging**: Apache access logs

### File Structure

```
whereU/
├── whereU.sh         # Main script
├── README.md           # This file
└── index.html          # Generated HTML file (created at runtime)
```

### Key Components

1. **Serveo Integration**: Establishes SSH tunnel for remote access
2. **HTML Generation**: Creates a Google Maps-like interface
3. **Location Tracking**: JavaScript geolocation with error handling
4. **Web Server**: Apache2 serves the phishing page
5. **Log Monitoring**: Real-time access log viewing

## Security Features

- **Input Validation**: URL format validation
- **Error Handling**: Comprehensive error handling for geolocation
- **Permission Checks**: Root privilege verification
- **Dependency Validation**: Checks for required software
- **Service Management**: Proper Apache2 service handling

## Captured Data

The tool captures the following information:

- **GPS Coordinates**: Latitude and longitude
- **Timestamp**: When the location was accessed
- **User Agent**: Browser information
- **IP Address**: Client IP address
- **Access Time**: Request timing

## Troubleshooting

### Common Issues

1. **Permission Denied**:
   ```bash
   sudo ./whereU.sh
   ```

2. **Apache2 Not Found**:
   ```bash
   sudo apt-get install apache2
   ```

3. **xterm Not Found**:
   ```bash
   sudo apt-get install xterm
   ```

4. **Serveo Connection Failed**:
   - Check internet connection
   - Verify Serveo.net is accessible
   - Try running the script again

### Log Locations

- **Apache Access Log**: `/var/log/apache2/access.log`
- **Apache Error Log**: `/var/log/apache2/error.log`

## Legal Notice

This tool is intended for:

- **Educational purposes**
- **Authorized penetration testing**
- **Security research**
- **Red team exercises**

**DO NOT USE** for:

- Unauthorized surveillance
- Illegal activities
- Privacy violations
- Malicious purposes

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Development Guidelines

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **Author**: yassin benhaida (@yasohm)
- **Serveo.net**: For providing tunneling services
- **Apache Foundation**: For the web server

## Support

If you encounter any issues or have questions:

- **Documentation**: Check this README and code comments

## Version History

- **v1.0**: Initial release with basic functionality
- **v1.1**: Added Google Maps-like interface
- **v1.2**: Enhanced error handling and security features
- **v1.3**: Improved UI/UX and added comprehensive documentation

---

**Remember**: Always use this tool responsibly and ethically. With great power comes great responsibility!