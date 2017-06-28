## Blob

[https://docs.microsoft.com/en-us/azure/storage/storage-azure-cli](https://docs.microsoft.com/en-us/azure/storage/storage-azure-cli)

### copy blob

```bash
# Copy blob from source account to destination account (destcontainer must exist, source-uri must be accessible)
az storage blob copy start \
    --account-name destaccountname \
    --account-key destaccountkey \
    --destination-blob destfile.png \
    --destination-container destcontainer \
    --source-uri https://sourceaccountname.blob.core.windows.net/sourcecontainer/sourcefile.png
```

Response

```json
{
  "completionTime": null,
  "id": "0ced5ea8-a2b3-4143-aea5-d0abc3082320",
  "progress": null,
  "source": null,
  "status": "success",
  "statusDescription": null
}
```

## VM

### Create VM with docker installed and Nginx container started

<https://docs.microsoft.com/en-us/azure/virtual-machines/scripts/virtual-machines-linux-cli-sample-create-docker-host?toc=%2fcli%2fazure%2ftoc.json>

```bash
#!/bin/bash

# Create a resource group.
az group create --name myResourceGroup --location westeurope

# Create a new virtual machine, this creates SSH keys if not present.
az vm create -g ascvd -n ascvd-docker --image UbuntuLTS --generate-ssh-keys \
  --admin-username jk --ssh-key-value "~/.ssh/id_rsa.pub"\ 
  --size Standard_D2_v2 --storage-sku Standard_LRS

# Open port 80 to allow web traffic to host.
  az vm open-port --port 80 --resource-group myResourceGroup --name myVM

# Install Docker and start container.
az vm extension set \
  --resource-group myResourceGroup \
  --vm-name myVM \
  --name DockerExtension \
  --publisher Microsoft.Azure.Extensions \
  --version 1.1 \
  --settings '{"docker": {"port": "2375"},"compose": {"web": {"image": "nginx","ports": ["80:80"]}}}'
```

