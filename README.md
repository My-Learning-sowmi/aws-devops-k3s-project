# AWS DevOps K3s Flask Deployment (Terraform + K3s + Traefik)

End-to-end deployment of a containerized Flask web application on a lightweight Kubernetes (K3s) cluster provisioned on AWS EC2 using Terraform.

## Architecture
Terraform (IaC) → AWS EC2 (`t3.micro`, Ubuntu 24.04, `ap-south-1`) → 2 GB Swap → K3s → Traefik Ingress (Port 80) → Flask Pod

## Key Components
- **Infrastructure as Code:** Terraform provisions the `t3.micro` EC2 instance and `k3s-flask-sg` security group (ports 22 & 80).
- **Container Orchestration:** K3s single-node control plane.
- **Ingress & App:** Traefik Ingress Controller routing HTTP traffic on port 80 to a Flask microservice (`flask-demo`).

## Troubleshooting Highlight
- **Challenge:** On a Free Tier `t3.micro` (1 GB RAM), K3s experienced memory pressure and instability.
- **Fix:** Added a 2 GB Linux swap file (`/swapfile`) and restarted K3s, stabilizing the control plane and allowing Traefik and the Flask pod to run cleanly (`1/1 Running`).

## Cleanup
All AWS resources were cleanly destroyed using `terraform destroy` after verification to avoid ongoing charges.

## Output Screenshots
![K3s Node Ready](nodes-ready.png)
![Flask Pod Running](pod-running.png)
![Browser Output](browser-output.png)

## Output Screenshots
![Screenshot 1](Screenshot%202026-12-30%20102648.png)
![Screenshot 2](Screenshot%202026-12-30%20102811.png)
![Screenshot 3](Screenshot%202026-12-30%20104653.png)
