![radar](https://github.com/33gl00/redTEAM/assets/148620820/52e25798-0031-4cca-b596-a2f10eac6198)

# REDTEAM

## STEPS

1. [DIG & WHOIS](#whois)
2. [TLD](#tld)
3. [CERTIFICATS](#crt)
4. [SUBDOMAIN](#sub)
5. [REVERSE IP x DNS LOOKUP](#reverse)
6. [SCAN](#scan)
    1. [PORTS](#nmap)
    2. [VULN](#vuln)
    3. [URL](#url)
7. [OSINT](#osint)
8. [ARCHIVES](#cache)
9. [SOURCE CODE](#src)
10. [IMAGES ET METADATA](#meta)
11. [ROBOTS AND SITEMAP](#robot)
12. [REVERSE FAVICON](#favicon)
13. [REVERSE COPYRIGHT](#copyright)
14. [GATHER](#gather)
15. [SOCIETE](#society)
16. [PEOPLE](#people)

***

### 1 - DIG & WHOIS  <a name="whois"></a>

```
whois 42.42.42.42
```
```
dig any domain_name
```
```
dig txt domain_name
```

[https://bgp.he.net/](https://bgp.he.net/)



***

### 2 - TLD  <a name="tld"></a>

[Gist/33gl00/TLD.py](https://gist.github.com/33gl00/31688e6e680207773fdd6320dc1a7855)


***

### 3 - CERTIFICATS  <a name="crt"></a>

- [crt.sh](https://crt.sh/)
- [interface UI](https://ui.ctsearch.entrust.com/ui/ctsearchui)


```
curl -s https://crt.sh/\?q\=eegloo.net\&output\=json | jq . | grep name | cut -d":" -f2 | grep -v "CN=" | cut -d'"' -f2 | awk '{gsub(/\\n/,"\n");}1;' | sort -u
```


***

### 4 - SUBDOMAIN  <a name="sub"></a>

#### Dorks
```
 site:*.eegloo.net
```
```
 site:*.*.eegloo.net
```

#### Tools
[theHarvester](https://github.com/laramies/theHarvester)
```
python3 theHarvester.py -d eegloo.net -b all -l 200
```

[DNSrecon](https://github.com/darkoperator/dnsrecon)
```
sudo apt install dnsrecon
dnsrecon  -d  domainName  -t  axfr
```

***

### 5 - REVERSE IP x DNS LOOKUP  <a name="reverse"></a>


[Reverse Whois](https://viewdns.info/reversewhois/)

[RapidDns](https://rapiddns.io/)

[HackerTarger](https://hackertarget.com)

```
curl https://api.hackertarget.com/reverseiplookup/?q=42.42.42.42
```

***

### 6 - SCAN  <a name="scan"></a>

#### PORTS <a name="nmap"></a>
##### Nmap
###### Usage

* Standard :
```
sudo nmap -sS -Pn 42.42.42.42 -o scanREPORT.txt
```
* Focus port & Check service version :
```
sudo nmap -sVC -Pn -p 22 42.42.42.42
```
* Complete :
```
sudo nmap -sVC -Pn -p- -t0 -T5 42.42.42.42 -oA scanREPORT
```
* IPs from file : `-iL fichier.txt`
<img width="893" alt="MEMO_NMAP_OPTION" src="https://github.com/33gl00/redTEAM/assets/148620820/51d14c11-11ce-493c-97f1-7f0075f6bb98">

###### SCOPE
* TOP 100 ports : `-F`
* TOP N ports : `--top-ports=1042`
* Check all ports : `-p-` or `-p 1-65535`
###### GUI
 ```sudo apt install zenmap```

###### MODE
* No ping discovery : `-P0` or `-Pn` 
* Dection service : `-sV`
* More aggressiv `-sV --version-intensity 5`
* Request timing : `-T1` > `-T5`
* Timing between ports check : `-t0`  `-t5`

###### Range 
* IPs : `192.168.1.1-20`  
* Subnet: `192.168.1.0/24`  

###### Report 
* Standard : `-oN NomDuFichier.txt`
* Save in xml : `-oX NomDuFichier`
* Save for grep : `-oG NomDuFichier`
* Save in all format : `-oA NomDuFichier`

###### Firewall 
* Aucun bit : `-sN 192.168.1.1`  (l'en-tête de l'indicateur TCP est 0)
* 0nly TCP FIN bit : `-sF 192.168.1.1`
* Drapeaux FIN, PSH et URG : `-sX 192.168.1.1` (arbe de noel)

#### VULN <a name="vuln"></a>

##### Nikto
```
target=42.42.42.42; nikto -h http://$target:80 | tee $target-nikto
```
##### SkipFish
Scanner de vulnérabilité pour les sites web, il est open-source et est développé en C par Google   
   
Basic scan :   
```
skipfish -o out_dir https://www.eegloo.net
```
With cookie to access authentificated pages   
```
skipfish -o out_dir -I urls_to_scan -X urls_not_to_scan -C cookie1=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX -C cookie2=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX  https://www.eegloo.net
```

#### URL <a name="url"></a>
##### DirSearch

[src](https://github.com/maurosoria/dirsearch)
```python
python3 dirsearch.py -e* --exclude-status=404 -w '<dico>' -u https://eegloo.net --random-agent -o <output file>
```
##### WordPress
###### Version
`CTRL + u`  
`CTRL + f`  
`wordpress?ver=`  
   
###### WPscan
[/WPscanteam/WPscan](https://github.com/)
```
target=10.0.0.1; wpscan --url http://$target:80 --enumerate u,t,p | tee $target-wpscan-enum
  ```
###### CVscan
[src](https://github.com/)

#### LFI

[memo](https://book.hacktricks.xyz/pentesting-web/file-inclusion)

***

### 7 - OSINT   <a name="osint"></a>



> Google Analytics ID or the same Adsense ID
> Identique == rapprochement src   

[osint.industries](https://osint.industries/)

***

### 8 - ARCHIVES  <a name="cache"></a>
#### WayBack Machine
[archive.org](https://archive.org/web/)


***

### 9 - SOURCE CODE  <a name="src"></a>


* Directory Listing
* /.git
`[gitdumper](https://github.com/arthaud/git-dumper)`
* Show hidden content
`[browser addon](https://github.com/33gl00/kadabra)`
* Amazon AWS (S3) buckets
`intext:NameofTheCompany inurl:amazonaws.com`
* Azure Blobs
`intext:NameofTheCompany inurl:blob.core.windows.net`
* Code
`[buckets](https://buckets.grayhatwarfare.com/)`
`[grep.app](https://grep.app)`
* Parse comment
`[parserAcheck]https://pypi.org/project/comment-parser/`

***

### 10 - IMAGES ET METADATA  <a name="meta"></a>

#### Scrap pictures
```
wget -nd -r -P /log/ -A jpeg,jpg,bmp,gif,png https://eegloo.net
```

#### exiftool
```
sudo apt install 
```
Extract Data 
```
exiftool -r -a -u -g1 ./folder/ > output.txt
```

***

### 11 - ROBOTS AND SITEMAP  <a name="robot"></a>

check `/robots.txt` and `/sitemap.xml`


***

### 12 - REVERSE FAVICON  <a name="favicon"></a>

#### SHODAN Dorks

#### Tools

[favFreak](https://github.com/devanshbatham/FavFreak)
````
cat urls.txt | python3 favfreak --shodan -o output
````

***

### 13 - REVERSE COPYRIGHT  <a name="copyright"></a>

You can Google Fu :   
   
● Copyright text   
● Terms of service text   
● Privacy policy text   
   
From a main target to glean related   

***

### 14 - GATHER  <a name="gather"></a>

[builtWith.com](https://builtwith.com/)

[domain.glass](https://domain.glass)


***

### 15 - SOCIETY  <a name="society"></a>


Job postings to understand the technologies and infrastructure used within the organization.

- [pappers.fr](https://www.pappers.fr/)  
- [societe.ninja](https://www.societe.ninja/)  
  

***

### 16 - PEOPLE  <a name="people"></a>
