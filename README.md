
# ITC 4247 | Final Project | SnakeYAML & VAmPI

This project contains static analysis of the SnakeYAML Java Library, as well as our developed fuzzer tool specifically made to compromise and test the documented vulnerabilities of the VAmPI project.


## Authors

- [@odysseas404 - Odysseas Ampatzis](https://github.com/odysseas404)
- [@TristanPerumal - Tristan Perumal](https://github.com/TristanPerumal)
- [@marayia - Maria Georgia Krousi](https://github.com/marayia)


## Deployment

To deploy our fuzzer against VAmPI:

1. Clone our repository with the following command:
    ```bash
    git clone https://github.com/odysseas404/ITC4247-Final-Project-SnakeYAML-VAmPI.git
    ```
    or simply download `fuzzer.py`.

2. Clone the VAmPI repository:
    ```bash
    git clone https://github.com/erev0s/VAmPI.git
    ```

3. Move into the VAmPI directory:
    ```bash
    cd VAmPI
    ```

4. Build and start the containers:
    ```bash
    docker compose up --build -d
    ```

5. Check which port the vulnerable instance is running on:
    ```bash
    docker ps
    ```
    This is most likely `5002` (the `vampi-vulnerable` container).

6. Populate the database:
    ```bash
    curl http://localhost:5002/createdb
    ```

7. Copy `fuzzer.py` into the `VAmPI` directory.

8. Run the fuzzer:
    ```bash
    python3 fuzzer.py --base-url http://localhost:5002 --spec openapi_specs/openapi3.yml
    ```

The results are written to `results.csv` and `results.json` in the `VAmPI` directory, and a summary of flagged anomalies is printed to the terminal.
