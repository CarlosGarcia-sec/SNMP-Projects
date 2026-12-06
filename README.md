# SNMP Project

This repository contains a collection of Python scripts for network monitoring and management using the SNMP (Simple Network Management Protocol).

## Included Scripts

- `snmpv3_garciagracia.py`: SNMPv3 Implementation
- `temp_monit_garciagracia.py`: Temperature Monitoring
- `ICMPgen_garciagracia.py`: ICMP Generator
- `alarm_garciagracia.py`: Alarm System
- `autodiscovery_garciagracia.py`: Device Auto-Discovery
- `BW_garciagracia.py`: Bandwidth Monitoring
- `walk_garciagracia.py`: SNMP Walk Implementation
- `set_garciagracia.py`: SNMP Set Operations
- `next_garciagracia.py`: SNMP Get-Next Operations
- `get_garciagracia.py`: SNMP Get Operations

## Requirements

- Python 3.x
- PySNMP
- Other script-specific requirements

## Installation

1. Clone this repository
2. Install the required dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Each script has its own specific functionality. Check the documentation within each file for more details on its use.

## Author

Carlos García Gracia

## Configuración de credenciales

`alarm_garciagracia.py` envía alertas por correo y lee las credenciales de variables de entorno, nunca del código:

```bash
export EMAIL_SENDER="remitente@gmail.com"
export EMAIL_PASSWORD="contraseña-de-aplicación"
export EMAIL_RECEIVER="destinatario@ejemplo.com"
python alarm_garciagracia.py
```
