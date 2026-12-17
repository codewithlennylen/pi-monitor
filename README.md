# pi-monitor
It started with a basic script to monitor my network speeds to use as evidence against an unreliable ISP

<img width="1541" height="899" alt="image" src="https://github.com/user-attachments/assets/aabdb2c5-d4a8-4c8c-a534-4da379835e01" />



## Running the stack

```bash
docker compose up -d
```

![alt text](assets/image.png)

- If running for the first time, docker will first pull the images from the relevant repos, this might take some time.

### Prometheus

- Open `http://<your-pi-ip>:9090/targets` in your browser.

### Unified Grafana Dashboard

- Open `http://<your-pi-ip>:3000` in your browser.
  - username: admin
  - password: badpassword


## Troubleshooting

**speedtest-exporter is unhealthy**
![alt text](image.png)

- ... 
