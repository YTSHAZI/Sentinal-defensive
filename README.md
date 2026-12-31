# Sentinal-defensive
Sentinel is a local cybersecurity monitoring dashboard that displays security alerts on your computer. 
Sentinel is a local cybersecurity monitoring dashboard that displays security alerts on your computer.
What it does
- Reads Suricata and Zeek security logs.
- Displays suspicious activity, IP addresses and alert priorities.
- Refreshes live logs every five seconds.
- Filters and searches security alerts.
- Exports reports in CSV and JSON.
- Works offline without an API key.
How to test it
Open PowerShell and run:
py .\pack_sentinel_defensive.py --run

Open http://127.0.0.1:8777 and click Sample data to see eight demonstration alerts.
