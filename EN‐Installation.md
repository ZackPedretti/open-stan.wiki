# 📦 Installation

Open STAN can be run locally or in production using Docker, or you can build it from source using Rust. Choose the method that best suits your environment.

[French version | Version française](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Installation)

---

## Option 1 — Using Docker (recommended)

Open STAN comes with a **production-ready Dockerfile**, which creates a lightweight Debian image containing the compiled Rust binary.

### Prerequisites
- Docker

### Clone the repository
```bash
git clone https://github.com/ZackPedretti/open-stan
cd open-stan
```

### **Build the Docker image**
```bash
docker build -t open-stan .
```

### **Run the server**
```bash
docker run -p 3000:3000 open-stan
```

The API will now be available at:
```
http://localhost:3000
```

### Notes

- The server listens on port 3000 (as defined in the Dockerfile)
- The binary is stripped to reduce image size and improve startup performance.
- Port 3000 on the host maps to port 3000 in the container (-p 3000:3000).

## Option 2 — Build From Source (Rust)

If you prefer to run Open STAN without Docker:

### Prerequisites
- Rust version 1.91 or higher
- Cargo installed

### Clone the repository
```bash
git clone https://github.com/ZackPedretti/open-stan
cd open-stan
```

### Build and run
```bash
cargo run --release
```

The API will now be available at:
```
http://localhost:3000
```

## Tips
- Docker is recommended for production environments to isolate dependencies and simplify deployment.
- If running directly with Rust, ensure your server has a compatible Rust version and required system libraries (ca-certificates, etc.).

## Future improvements
- Creating a lighter docker image using musl would be nice, but I have not found a way to make it work since the `reqwest` crate uses OpenSSL.

See [Usage Guide](https://github.com/ZackPedretti/open-stan/wiki/EN%E2%80%90Usage-Guide) to explore endpoints and example requests.