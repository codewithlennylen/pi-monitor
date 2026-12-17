# pi-monitor
It started with a basic script to monitor my network speeds to use as evidence against an unreliable ISP

<img width="1547" height="983" alt="image" src="https://github.com/user-attachments/assets/7ae321f9-de3f-4934-a7b0-ea7ca97c7882" />





## Running the stack

```bash
docker compose up -d
```

![alt text](assets/image.png)

- If running for the first time, docker will first pull the images from the relevant repos, this might take some time.

### Prometheus

- Open `http://<your-pi-ip>:9090/targets` in your browser.

<img width="1865" height="560" alt="image" src="https://github.com/user-attachments/assets/1db6e9de-2305-41a1-b44d-4ee07f7292d3" />


### Unified Grafana Dashboard

- Open `http://<your-pi-ip>:3000` in your browser.
  - username: admin
  - password: badpassword


## Troubleshooting

**speedtest-exporter is unhealthy**
![alt text](image.png)

- ... 
