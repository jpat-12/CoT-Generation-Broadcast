[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/jpat)
> [!WARNING]
> **This repo is deprecated. Don't use it for new installs.** It gets no new features or fixes.
>
> Use one of these instead:
> - **[TeamAwearnessKit-Esri-Integration](https://github.com/jpat-12/TeamAwearnessKit-Esri-Integration)**: sends Survey123 and ArcGIS features to TAK Server.
> - **[infra-TAK](https://github.com/takwerx/infra-TAK)**: if you already run it, its ETL Runner includes an ArcGIS feed. Survey123 stores its answers in ArcGIS.

# CoT-Generation from Survey123 Data #

This script automates the installation of necessary dependencies and formats everything for COT-Generation from Survey123 Data.
![CoTBreakdown](img/CoTBreakdown.png?raw=true "CoTBreakdown")


## LINKS ## 
**[Youtube Install Walkthrough](https://www.youtube.com/watch?v=eMRZVkyE-1U)** <br /><br />
**[MAKE](https://us1.make.com/)**<br />


## Usage ##
```bash
cd /opt/cot-gen && ./script.sh
```

## Centos/RedHat Install ##
```bash
sudo yum install git && cd /tmp && git clone https://github.com/jpat-12/CoT-Generation-Broadcast.git && cd CoT-Generation-Broadcast && chmod +x centos.sh && ./centos.sh && cd /opt/cot-gen
```
## Ubuntu/Debian Install ##
```bash
sudo apt install git && cd /tmp && git clone https://github.com/jpat-12/CoT-Generation-Broadcast.git && cd CoT-Generation-Broadcast && chmod +x ubuntu.sh && ./ubuntu.sh && cd /opt/cot-gen
```

## Troubleshooting ##
1. `csv-download.sh` fetches the sheet without signing in, so the sheet must be shared by link. Anyone who has its file ID can then read it: keep the ID out of public places, and stop sharing the sheet when the mission ends.
2. Make sure you have the "Event" sheet all the way to the left hand side of the screen inside Google Sheets 
3. Make sure your cert.pem & key.pem files are not at 0 kb. This could be the case if you typed your password in wrong.
```bash
cd /opt/tak/certs/files && openssl pkcs12 -clcerts -nokeys -in Survey123.p12 -out Survey123.cert.pem && openssl pkcs12 -nocerts -nodes -in Survey123.p12 -out Survey123.key.pem

``` 
4. Make sure your Node-Red file call is correct (If node-red & cot-gen [a stock verison] are being run on the same machine https://127.0.0.1/COT-BROADCAST.xml will work). The installers only let this machine fetch `COT-BROADCAST.xml`/`.txt`; other hosts get 403.
5. Make sure you are running the script.sh (/opt/cot-gen/script.sh) and Node Red at the same time. 
6. If there are no errors in the log, but nothing happens check that the node red server is running by going to http://localhost:1880




## TO DO ##
1. Push iconsets automatically to TAKServer
2. Make Cot-Gen a service enabled on startup 
3. Make Node-Red a service for Centos7 installer

## Iconset Creation Script ## 
```bash
sudo mkdir -p /opt/icons && git clone https://github.com/jpat-12/Incident-Icons.git /opt/icons
```
```bash
cd /tmp && git clone https://github.com/jpat-12/CoT-Generation-Broadcast.git && cd CoT-Generation-Broadcast && cd iconset && chmod +x iconset-gen.sh && ./iconset-gen.sh
```
