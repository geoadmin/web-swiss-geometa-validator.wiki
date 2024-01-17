#### Requirements
Python package `requests` and `geopycat`

#### Run a test by comparing the validity of a given amount of metadata.
```python
import requests
import geopycat
import random

TEST_FILES = 137

geocat = geopycat.geocat(env="prod")
uuids_invalid = geocat.get_uuids(q="valid:0")

uuids_valid = geocat.get_uuids(valid_only=True)

for uuid in random.sample(uuids_valid, TEST_FILES):

    try:
        md = geocat.get_metadata_from_mef(uuid=uuid)
    except:
        continue

    files = [
        ('files', (uuid + ".xml", md))
    ]

    r = requests.post(url="http://localhost:5000/api/validate",
        files=files
    )

    if r.json()[0]["valid"] != "yes":
        print(geopycat.utils.warningred(f"{uuid} : failed (is invalid but should be valid)"))
    else:
        print(geopycat.utils.okgreen(f"{uuid} : passed"))

for uuid in random.sample(uuids_invalid, TEST_FILES):

    try:
        md = geocat.get_metadata_from_mef(uuid=uuid)
    except:
        continue

    files = [
        ('files', (uuid + ".xml", md))
    ]

    r = requests.post(url="http://localhost:5000/api/validate",
        files=files
    )

    if r.json()[0]["valid"] != "no":
        print(geopycat.utils.warningred(f"{uuid} : failed (is valid but should be invalid)"))
    else:
        print(geopycat.utils.okgreen(f"{uuid} : passed"))
```
#### Get validity report for one metadata
```python
UUID = "bla-bla-bla"

md = geocat.get_metadata_from_mef(uuid=UUID)

files = [
    ('files', (UUID + ".xml", md))
]

r = requests.post(url="http://localhost:5000/api/validate",
    files=files
)

print(r.json())
```