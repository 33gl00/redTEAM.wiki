![radar](https://github.com/33gl00/redTEAM/assets/148620820/52e25798-0031-4cca-b596-a2f10eac6198)

# REDTEAM
RECONNAISSANCE


## STEPS

1. [DIG & WHOIS](#whois)
2. [TLD](#tld)
3. [CERTIFICATS](#crt)
4. [SUBDOMAIN](#sub)
5. [REVERSE IP x DNS LOOKUP](#reverse)
6. [SCAN](#scan)
7. OSINT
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
 site:*.la_target.net
```
```
 site:*.*.la_target.net
```

#### Tools
[theHarvester](https://github.com/laramies/theHarvester)
```
python3 theHarvester.py -d la_target.net -b all -l 200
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

#### hackerTarget
[site](https://hackertarget.com)
```
curl https://api.hackertarget.com/reverseiplookup/?q=42.42.42.42
```

***

### 6 - SCAN  <a name="scan"></a>

#### PORTS

#### VULN

#### URL

#### LFI


***

### 7 - OSINT  




***

### 8 - ARCHIVES  <a name="cache"></a>




***

### 9 - SOURCE CODE  <a name="src"></a>




***

### 10 - IMAGES ET METADATA  <a name="meta"></a>




***

### 11 - ROBOTS AND SITEMAP  <a name="robot"></a>




***

### 12 - REVERSE FAVICON  <a name="favicon"></a>




***

### 13 - REVERSE COPYRIGHT  <a name="copyright"></a>




***

### 14 - GATHER  <a name="gather"></a>




***

### 15 - SOCIETE  <a name="society"></a>




***

### 16 - PEOPLE  <a name="people"></a>
