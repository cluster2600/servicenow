# ServiceNow Automation Scripts

A collection of Python utilities and automation scripts for interacting with the **ServiceNow REST API**, focused on common ITSM workflows: incident management, CMDB lookups, change requests, and report generation.

---

## Features

- 🎫 **Incident Management** – Create, update, and close incidents programmatically
- 🔍 **CMDB Lookups** – Query Configuration Items (CIs) and their relationships
- 📋 **Change Requests** – Automate change request lifecycle via API
- 📊 **Reporting** – Export table data to CSV/JSON for downstream processing
- 🔐 **Authentication** – Supports Basic Auth and OAuth 2.0

---

## Requirements

- Python 3.8+
- A ServiceNow instance (Developer instance available free at [developer.servicenow.com](https://developer.servicenow.com))
- REST API credentials

Install dependencies:

```bash
pip install requests python-dotenv
```

---

## Configuration

Copy the example environment file and fill in your credentials:

```bash
cp .env.example .env
```

`.env` format:

```env
SN_INSTANCE=https://your-instance.service-now.com
SN_USERNAME=your_username
SN_PASSWORD=your_password
# Or for OAuth:
SN_CLIENT_ID=your_client_id
SN_CLIENT_SECRET=your_client_secret
```

---

## Usage Examples

### List open incidents

```python
from servicenow import ServiceNowClient

client = ServiceNowClient()
incidents = client.get_incidents(state="open", limit=10)
for inc in incidents:
    print(f"{inc['number']}: {inc['short_description']}")
```

### Create an incident

```python
client.create_incident(
    short_description="Application unreachable",
    caller_id="john.doe",
    urgency=2,
    impact=2,
)
```

### Query CMDB for a server

```python
ci = client.get_ci(name="prod-web-01")
print(ci["ip_address"], ci["environment"])
```

---

## API Reference

The ServiceNow REST API documentation is available at:
- [REST API Explorer](https://docs.servicenow.com/bundle/sandiego-application-development/page/integrate/inbound-rest/concept/use-REST-API-Explorer.html)
- [Table API](https://docs.servicenow.com/bundle/sandiego-application-development/page/integrate/inbound-rest/concept/c_TableAPI.html)

---

## License

MIT License — see [LICENSE](LICENSE) for details.
