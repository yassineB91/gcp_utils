# gcp_utils

Lightweight Python helpers for common Google Cloud operations:
- BigQuery table operations and GCS loads
- GCS object listing/deletion
- Pub/Sub message publishing

## Repository Layout

```text
gcp_utils/
  __init__.py
  bigquery_util.py
  gcs_util.py
  pubsub_util.py
requirements.txt
```

## Requirements

- Python 3.9+
- Google Cloud credentials with permissions for the services you use

Install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Authentication

This project uses Google Cloud Python clients, so set Application Default Credentials before running code:

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account.json"
```

Or authenticate locally with:

```bash
gcloud auth application-default login
```

## Usage

### BigQuery

```python
from google.cloud import bigquery
from gcp_utils.bigquery_util import BigQuery

client = bigquery.Client(project="my-project")
bq = BigQuery(client)

# Truncate table
bq.truncate("my-project", "analytics", "events")

# Insert JSON rows
rows = [{"id": 1, "name": "alice"}]
bq.insert_row(rows, "my-project", "analytics", "users")

# Load from GCS
bq.load_file(
    project="my-project",
    dataset="analytics",
    table="users",
    gcs_uri="gs://my-bucket/users.csv",
    file_type="csv",      # csv | json
    write_mode="append",  # append | truncate
)
```

### Cloud Storage (GCS)

```python
from google.cloud import storage
from gcp_utils.gcs_util import Gcs

client = storage.Client(project="my-project")
gcs = Gcs(client)

# List objects
for blob in gcs.list_bucket_content("my-bucket"):
    print(blob.name)

# Delete object
gcs.delete_bucket_object("my-bucket", "path/to/file.csv")
```

### Pub/Sub

```python
from google.cloud import pubsub_v1
from gcp_utils.pubsub_util import PubSub

publisher = pubsub_v1.PublisherClient()
ps = PubSub(publisher)

ps.publish_payload("my-project", "my-topic", b'{"event": "created"}')
```

## Notes

- Utility methods log errors and do not re-raise exceptions.
- `PubSub.publish_payload` expects `payload` as `bytes`.
- `BigQuery.insert_row` expects a list of dict rows (for `insert_rows_json`).
