# Infrastructure Setup 

## Accretion of Titan

Provision Machine
- (Install Ubuntu)
- Install Nvidia Drivers + CUDA + nvidia container toolkit
  - https://documentation.ubuntu.com/server/how-to/graphics/install-nvidia-drivers/
  - https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
- Install k3s
  - https://docs.k3s.io/quick-start
  - https://docs.k3s.io/advanced#nvidia-container-runtime
- Export k3s kubecontext
- Install helm
- Install helm diff

Deploy Charts
- Deploy victoria metrics
- Deploy NVIDIA-GPU-OPERATOR
- Deploy test pod

## Future Improvements

- Talos linux
- Script options for super lightwieght vs addons (grafana etc)
- Video of BIOS to running edge k8s inference server in single click! 