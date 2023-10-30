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
```echo %username%```     
```net users``` or ```dir C:\Users``` or ```whoami /all```  
 or
```
Get-ChildItem C:\Users -Force | select Name
```
###### session <a name="session"></a>
```qwinsta```
###### sudoers  <a name="sudoers"></a>
> ?

***

### 2. SYSTEM  <a name="sys"></a>

###### OS  <a name="os"></a>
`systeminfo`
```
systeminfo | findstr /B /C:"Nom" /C:"Version" /C:"Domaine"
```
```
systeminfo | findstr /B /C:"OS Name" /C:"OS Version"
```
###### VAR ENV  <a name="env"></a>
`dir env:`
```
Get-ChildItem Env: | ft Key,Value
```
###### SERVICES   <a name="service"></a>
> tasklist /SVC
`net start`   
`Get-Service`   
###### PROCESSUS  <a name="proc"></a>
> tasklist /SVC
```???```
###### DRIVERS  <a name="driver"></a>
```
Get-PSDrive | where {$_.Provider -like "Microsoft.PowerShell.Core\FileSystem"}| ft Name,Root
```
###### APPLICATIONS  <a name="app"></a>
```
Get-ChildItem 'C:\Program Files', 'C:\Program Files (x86)' | ft Parent,Name,LastWriteTime
```
```
Get-ChildItem 'C:\Program Files', 'C:\Program Files (x86)' | ft Parent,Name,LastWriteTime
```
###### FILES  <a name="files"></a>
```
```

###### CRONTAB  <a name="cron"></a>
```
```

***

### 3. NETWORK  <a name="network"></a>

###### FireWall  <a name="fw"></a>
`netsh firewall show state`    
`netsh firewall show config`
###### Host  <a name="host"></a>
`type C:\Windows\System32\drivers\etc\hosts`
###### DNS  <a name="dns"></a>
###### ARP  <a name="arp"></a>
`arp -A`
###### Routes  <a name="route"></a>
`route print`
```
Get-NetRoute -AddressFamily IPv4 | ft DestinationPrefix,NextHop,RouteMetric,ifIndex
```
###### Ports   <a name="port"></a>
`netstat -ano`


***

### 4. PASSWORD  <a name=""></a>

###### policy  <a name="policy"></a>
`net accounts`
###### navigateurs  <a name=""></a>
> ??? chemin vers les fichiers de pass
###### credentials from memory  <a name=""></a>
`cmdkey /list`
###### fichiers  <a name="passwdFile"></a>
```
findstr /si password *.xml *.ini *.txt
```
```
dir /s *pass* == *cred* == *vnc* == *.config*
```
###### SAM <a name="sam"></a>
###### Golden Ticket <a name="ticket"></a>

***

### 5. TRUC DE SIOUX  <a name="sioux"></a>

###### history  <a name="history"></a>
cat (Get-PSReadlineOption).HistorySavePath
###### Clipboard  <a name="cc"></a>
powershell -command "Get-Clipboard"
######  cookies  <a name="cookie"></a>
> Extract session cookie from browser
###### prompt  <a name="shell"></a>
> "Windows Help and Support" (Windows + F1), search for "command prompt", click on "Click to open Command Prompt"    

  > C:\Windows\System32\bash.exe    
  > C:\Windows\System32\wsl.exe
###### Bin
> check deleted files 
