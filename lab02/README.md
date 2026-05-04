# Laboratorio 2
---
## Instalar Terraform

### 1. Instalar dependencias

`sudo apt-get update && sudo apt-get install -y gnupg software-properties-common`

### 2. Agregar clave GPG de HashiCorp

```bash
wget -O- https://apt.releases.hashicorp.com/gpg | \
gpg --dearmor | \
sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
```
### 3. Agregar repositorio oficial

```bash
`echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com/ $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list`
```

### 4. Instalar Terraform

```bash
sudo apt-get update
sudo apt-get install terraform
```

---

### Verificar instalación

```bash
terraform -v
```

---

## Para iniciar

```bash
terraform init
```