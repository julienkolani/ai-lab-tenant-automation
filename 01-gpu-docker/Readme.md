# 1 : rendre le GPU visible dans un conteneur Docker

- Installation du NVIDIA Container Toolkit
- Déclaration du runtime nvidia à Docker, puis génération de la description CDI du GPU
- Test de nvidia-smi depuis un conteneur CUDA

> Note
- Par défaut, un conteneur ne voit pas le GPU : c'est le Container Toolkit qui l'y amène
- CDI (Container Device Interface) : un fichier standard qui décrit un périphérique pour les conteneurs
- Docker cherchait une description AMD (ROCm installé) : il a fallu générer celle de NVIDIA
- La liste des processus est vide dans le conteneur à cause du namespace PID (`--pid=host` les fait réapparaître)

## Cmds

```bash
# Installer le toolkit
sudo pacman -S nvidia-container-toolkit

# Déclarer le runtime nvidia à Docker, puis redémarrer Docker
sudo nvidia-ctk runtime configure --runtime=docker
cat /etc/docker/daemon.json
sudo systemctl restart docker
```

```json
{
    "runtimes": {
        "nvidia": {
            "args": [],
            "path": "nvidia-container-runtime"
        }
    }
}
```

```bash
# Premier test : échec
docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
# docker: Error response from daemon: AMD CDI spec not found

# Correction : générer la description CDI du GPU NVIDIA
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
nvidia-ctk cdi list

# Test : réussi
docker run --rm --device nvidia.com/gpu=all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

```
|   0  NVIDIA GeForce RTX 2070 ...    Off |   00000000:01:00.0 Off |                  N/A |
| N/A   49C    P8              5W /   35W |     972MiB /   8192MiB |      3%      Default |
...
|  No running processes found                                                             |
```