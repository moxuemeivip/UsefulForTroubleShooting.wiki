To create windows VM and config the network rule by PowerShell command  

Open the Azure Cloud Shell  
<img width="336" height="51" alt="image" src="https://github.com/user-attachments/assets/c5d3f652-8f6f-46c7-8dab-9422fe38ee9b" /><br>

### To create windows VM
```PowerShell
az vm create 
  --resource-group "lulu-compute-resources" 
  --name "luluwindows11" 
  --size "Standard_D2s_v5" 
  --public-ip-sku "Standard" 
  --image "MicrosoftWindowsDesktop:windows-11:win11-23h2-ent:latest" 
  --admin-username "testuser" 
  --admin-password "yourPassWord!"

```

<img width="507" height="247" alt="image" src="https://github.com/user-attachments/assets/7d060bd4-d5e7-4d31-8569-bf2f7a5ede97" /><br>

Go to VM Overview and get the public IP, to connect with RDP  
### Check and create new network rule  
Run the following az vm list-ip-addresses command to get your VM's IP address and store the result as a Bash variable  
```bash
IPADDRESS="$(az vm list-ip-addresses \
  --resource-group "lulu-compute-resources" \
  --name luluwindows11 \
  --query "[].virtualMachine.network.publicIpAddresses[*].ipAddress" \
  --output tsv)"
```

Run the following to print your VM's IP address to the console  
```bash
echo $IPADDRESS
```

Run the following **az network nsg list** command to list the network security groups  
```Azure CLI
az network nsg list --resource-group "lulu-compute-resources" --query '[].name' --output tsv
```
Run the following az network nsg rule list command to list the rules 
```Azure CLI
az network nsg rule list --resource-group "lulu-compute-resources" --nsg-name luluwindows11NSG
``` 

Run the az network nsg rule list command a second time. This time, use the --query argument to retrieve only the name, priority, affected ports, and access (Allow or Deny) for each rule.   
```Azure CLI
az network nsg rule list --resource-group "lulu-compute-resources" --nsg-name luluwindows11NSG --query '[].{Name:name, Priority:priority, Port:destinationPortRange, Access:access}' --output table
``` 
<img width="634" height="22" alt="image" src="https://github.com/user-attachments/assets/a6c52ccf-e9f5-49c5-9c11-0b851f68b685" /><br>

```Azure CLI
az network nsg rule create --resource-group "lulu-compute-resources" --nsg-name luluwindows11NSG --name allow-http --protocol tcp --priority 100 --destination-port-range 80 --access Allow
``` 

### Use RDP to remotely connect to the VM and configure the Windows firewall + IIS web server  

```PowerShell
# 允许HTTP流量通过Windows防火墙
New-NetFirewallRule -DisplayName "Allow-HTTP-80" -Direction Inbound -LocalPort 80 -Protocol TCP -Action Allow
``` 

安装IIS Web服务器

```PowerShell
# 以管理员身份运行PowerShell，执行以下命令安装核心IIS功能
Enable-WindowsOptionalFeature -Online -FeatureName IIS-WebServerRole, IIS-WebServer, IIS-CommonHttpFeatures, IIS-HttpErrors, IIS-ApplicationDevelopment, IIS-NetFxExtensibility45, IIS-HealthAndDiagnostics, IIS-HttpLogging, IIS-LoggingLibraries, IIS-RequestMonitor, IIS-Security, IIS-RequestFiltering, IIS-Performance, IIS-WebServerManagementTools, IIS-ManagementConsole -All
``` 
安装完成后，可以通过以下命令验证IIS是否成功安装：
```PowerShell
# 验证IIS是否运行
Get-Service W3SVC

# 查看已安装的IIS功能
Get-WindowsOptionalFeature -Online | Where-Object {$_.FeatureName -like "IIS-*" -and $_.State -eq "Enabled"}
``` 

通过浏览器访问 http://localhost 来确认IIS是否正常工作
<img width="1758" height="611" alt="image" src="https://github.com/user-attachments/assets/411f1f19-78fb-42e3-8532-c03233511aa2" /><br>

Run the same curl command from Azure Cloud Shell  
```bash
curl --connect-timeout 5 http://$IPADDRESS
```

<img width="687" height="553" alt="image" src="https://github.com/user-attachments/assets/d08f1a8e-ad9a-46c0-a90a-b9c43c49ee7f" /><br>







