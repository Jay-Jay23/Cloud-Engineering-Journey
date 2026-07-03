# Create VM using Azure CLI

## Learning resource

https://learn.microsoft.com/en-us/cli/azure/azure-cli-vm-tutorial-1?view=azure-cli-latest&tabs=bash

## Start with creating a Resource Group

<img src="https://github.com/Jay-Jay23/Cloud-Engineering-Journey/blob/main/Using-the-Azure-Cli/image.png" alt="topology">

```
az group create --name VMCLiResource --location "South Africa North"
```

### OR

### create Bash shell variables

```
resourceGroup=VMCLiResource
location="South Africa North"

az group create --name $resourceGroup --location $location
```

## Set the Resource Group as default (Optional)

```
az config set defaults.group=VMCLiResource
```

## Create VM with Vnet

<img src="https://github.com/Jay-Jay23/Cloud-Engineering-Journey/blob/main/Using-the-Azure-Cli/image-1.png" alt="topology">

```
az vm create \
 --resource-group VMCLiResource \
 --name cli-vm \
 --image Ubuntu2404 \
 --size Standard_D2s_v3 \
 --vnet-name VMCLi-vnet \
 --subnet Cli1-vnet \
 --admin-username azureuser \
 --generate-ssh-keys \
 --output json \
 --verbose
```

### OR

### create Bash shell variables

```
vmName=cli-vm
resourceGroup=VMCLiResource
location="South Africa North"

az vm create --resource-group $resourceGroup --name $vmName --image Ubuntu2204 --vnet-name $vnetName --subnet $subnetName --generate-ssh-keys --output json --verbose
```

## Delete the Resource Group to delete all the resources

<img src="https://github.com/Jay-Jay23/Cloud-Engineering-Journey/blob/main/Using-the-Azure-Cli/image-2.png" alt="topology">

```
az group delete --name VMCLiResource
```
