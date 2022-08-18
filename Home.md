Welcome to the jalapeno wiki!

# Todo
- ~~Create architecture pics~~
- De-jankfiy k8s
    - Remove persistent volumes
    - Adopt operators (at least for Arango)
    - Hooks for GKE/EKS/etc.
- Build a toy app that assigns costs to links and presents "cheapest path" API
- Create Helm chart to simplify deployment across environments
- Adopt an API GW pattern
- Lightweight dev mode
    - ~~Arango + Influx + Grafana + Topology-AIO~~
    - Template/framework for bouncing between minimal and non-minimal mode (involve Kafka or don't)
- Template for new services
    - Define workflow for testing and deploying a Jalapeno service
    - Define workflow for adopting a Jalapeno service
        - Spinup
        - Point at topology (with proper configs, etc.)
- Connect to eBPF/Cilium
- TE Tunnel topology
- GUI for visualization
- Connect workloads to graph and visualize in GUI
