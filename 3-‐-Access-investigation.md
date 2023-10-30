# REDTEAM
**After take computer's access, go investigate**

## STEPS

1. [USER](#user)   
> [who](#whoami)    
> [session](#session)    
> [sudoers](#sudoers)    
2. [SYSTEM](#sys) 
> [OS](#os)    
> [VAR ENV](#env)    
> [SERVICES](#service)     
> [PROCESSUS](#proc)    
> [DRIVERS](#driver)    
> [APPLICATIONS](#app)    
> [FILES](#file)    
> [CRONTAB](#cron)    
3. [NETWORK](#network) 
> [FireWall](#fw)    
> [HOST](#host)    
> [DNS](#dns)    
> [ARP](#arp)    
> [ROUTES](#route)    
> [PORTS](#port)     
4. [PASSWORD](#passwd) 
> [policy](#policy)    
> [browser](#nav)    
> [save in memory](#memory)    
> [fichiers](#passwdfile)    
> [SAM](#sam)    
> [Golden Ticket](#ticket)    
5. [TRUC DE SIOUX](#sioux) 
> [history](#history)    
> [press papier](#cc)    
> [credentials cached](#cache)    
> [cookie](#cookie)     
> [prompt](#shell)     

***
***

### 1. USER    <a name="user"></a>
###### who  <a name="whoami"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   

```echo %username%```     
```net users``` or ```dir C:\Users``` or ```whoami /all```  
 or
```
Get-ChildItem C:\Users -Force | select Name
```   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### session <a name="session"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
```qwinsta```
   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### sudoers  <a name="sudoers"></a>   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
> ?

***

### 2. SYSTEM  <a name="sys"></a>
###### OS  <a name="os"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
`systeminfo`
```
systeminfo | findstr /B /C:"Nom" /C:"Version" /C:"Domaine"
```
```
systeminfo | findstr /B /C:"OS Name" /C:"OS Version"
```   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### VAR ENV  <a name="env"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
`dir env:`
```
Get-ChildItem Env: | ft Key,Value
```   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### SERVICES   <a name="service"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
> tasklist /SVC
`net start`   
`Get-Service`      
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### PROCESSUS  <a name="proc"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
> tasklist /SVC
```???```   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### DRIVERS  <a name="driver"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
```
Get-PSDrive | where {$_.Provider -like "Microsoft.PowerShell.Core\FileSystem"}| ft Name,Root
```   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### APPLICATIONS  <a name="app"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
```
Get-ChildItem 'C:\Program Files', 'C:\Program Files (x86)' | ft Parent,Name,LastWriteTime
```
```
Get-ChildItem 'C:\Program Files', 'C:\Program Files (x86)' | ft Parent,Name,LastWriteTime
```   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### FILES  <a name="files"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
```
```   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   

###### CRONTAB  <a name="cron"></a>   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
```
```

***

### 3. NETWORK  <a name="network"></a>

###### FireWall  <a name="fw"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
`netsh firewall show state`    
`netsh firewall show config`   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### Host  <a name="host"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
`type C:\Windows\System32\drivers\etc\hosts`   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### DNS  <a name="dns"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)      
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### ARP  <a name="arp"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
`arp -A`   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### Routes  <a name="route"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
`route print`
```
Get-NetRoute -AddressFamily IPv4 | ft DestinationPrefix,NextHop,RouteMetric,ifIndex
```   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### Ports   <a name="port"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
`netstat -ano`   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   


***

### 4. PASSWORD  <a name=""></a>

###### policy  <a name="policy"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
`net accounts`
###### navigateurs  <a name=""></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)
![apple](https://github.com/33gl00/redTEAM/assets/148620820/f3ed7f31-2cc1-4686-b729-82811d81b68e)   

> ??? chemin vers les fichiers de pass
###### credentials from memory  <a name=""></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
`cmdkey /list`   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### fichiers  <a name="passwdFile"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
```
findstr /si password *.xml *.ini *.txt
```
```
dir /s *pass* == *cred* == *vnc* == *.config*
```   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### SAM <a name="sam"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
###### Golden Ticket <a name="ticket"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   

***

### 5. TRUC DE SIOUX  <a name="sioux"></a>

###### history  <a name="history"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
cat (Get-PSReadlineOption).HistorySavePath   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
###### Clipboard  <a name="cc"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
powershell -command "Get-Clipboard"   
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
######  cookies  <a name="cookie"></a>
> Extract session cookie from browser
###### prompt  <a name="shell"></a>
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)   
> "Windows Help and Support" (Windows + F1), search for "command prompt", click on "Click to open Command Prompt"    

  > C:\Windows\System32\bash.exe    
  > C:\Windows\System32\wsl.exe
###### Bin
> check deleted files 
![img](https://github.com/33gl00/redTEAM/assets/148620820/c558927d-9ff7-4d73-8108-1886875f94c0)      
![linux](https://github.com/33gl00/redTEAM/assets/148620820/e39e926a-699d-4295-8749-e26d84f2a380)   
