# AsyncLikes

**Asynchronous Flask & `aiohttp` Like Request API**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Async-000000.svg)](https://flask.palletsprojects.com/)

AsyncLikes is an asynchronous Python Flask REST API powered by `aiohttp`, Protocol Buffers, AES encryption, and MongoDB (`pymongo`) for handling concurrent player lookup and like dispatch requests.

> **Security Note:** Before deploying publicly, always move database URIs, API keys, and client IDs into environment variables instead of keeping them in source files.
>
> **Disclaimer:** Provided for educational and research purposes only.

---

## Features

- **Async Request Dispatch**: Uses `asyncio` and `aiohttp` (`app/request_handler.py`) for concurrent HTTP calls.
- **Protobuf & Encryption**: Handles encoding/decoding via `proto/` modules (`like_pb2`, `like_count_pb2`, `uid_generator_pb2`) and `app/encryption.py`.
- **MongoDB Token State**: Stores and tracks token state in MongoDB via `pymongo`.
- **Vercel Deployment**: Includes `vercel.json` configuration.

---

## Requirements

- Python 3.10+
- MongoDB connection URI
- Dependencies in `requirements.txt` (`flask[async]`, `aiohttp`, `pymongo`, `pycryptodome`, `protobuf`, `requests`, `gunicorn`)

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/lokeshpkz/AsyncLikes.git
   cd AsyncLikes
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure MongoDB & secrets**
   Configure your MongoDB URI and API keys securely via environment variables before running.

4. **Start the server**
   ```bash
   python main.py
   ```

---

## API Endpoints

### Health Check
`GET /`

### Send Likes
`GET /like?uid=<player_uid>&region=<region>`

| Parameter | Required | Description |
| --- | --- | --- |
| `uid` | Yes | Target player UID |
| `region` | Yes | Target server region |

---

## Contributing & Security

- Please read [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- To report exposed secrets or vulnerabilities, see [SECURITY.md](SECURITY.md).

## License

Licensed under the [MIT License](LICENSE).
