# CoT-Generation from Survey123 data

Shows answers from an online survey as points on a TAK map: someone in the field fills in a form, and the report
appears on everyone's map.

> [!WARNING]
> **This repo is deprecated. Don't use it for new installs.** It gets no new features or fixes.
>
> - **New setup:** use [infra-TAK](https://github.com/takwerx/infra-TAK). Its ETL Runner includes an ArcGIS feed, and
>   Survey123 stores its answers in ArcGIS.
> - **Existing Survey123 to TAK Server setup:** see
>   [TeamAwearnessKit-Esri-Integration](https://github.com/jpat-12/TeamAwearnessKit-Esri-Integration), which still gets
>   fixes.

The rest of this page is for people who already run it.

**The terms**

- **TAK** (Team Awareness Kit): a family of map apps that show a team where everyone is. **TAK Server** connects them.
- **CoT** (Cursor on Target): the message format TAK uses for a point on the map.
- **[Survey123](https://survey123.arcgis.com)**: Esri's app for forms.
- **[Make](https://www.make.com/)**: a service that copies each survey answer into a Google Sheet.
- **[Node-RED](https://nodered.org)**: a tool that sends the result to TAK Server.

## How it works

![How a survey answer becomes a point on the map](img/CoTBreakdown.png?raw=true "CoTBreakdown")

1. Make copies each Survey123 answer into a Google Sheet, on a sheet named "Event".
2. `csv-download.sh` downloads that sheet.
3. `convert-csv.py` writes it to `/var/www/html/COT-BROADCAST.xml`.
4. Node-RED reads that file and sends each line to TAK Server.

`script.sh` repeats steps 2 and 3 for as long as it runs.

## What you need

- TAK Server on the same machine (Ubuntu, Debian, CentOS or Red Hat), and an account that can use `sudo`
- A survey, a Make account that fills a Google Sheet from it, and the sheet's **file ID**: the long code in its
  address, between `/d/` and `/edit`
- The sheet shared by link. **Anyone who has the ID can then read it**, so keep the ID private and stop sharing the
  sheet when the mission ends

The [video walkthrough](https://www.youtube.com/watch?v=eMRZVkyE-1U) shows the whole set-up.

## Install

The installer asks questions as it goes. Run it from `/tmp`, because it looks for its files there.

**Ubuntu or Debian**

```bash
sudo apt install git
cd /tmp
git clone https://github.com/jpat-12/CoT-Generation-Broadcast.git
cd CoT-Generation-Broadcast
chmod +x ubuntu.sh
./ubuntu.sh
```

**CentOS or Red Hat**

```bash
sudo yum install git
cd /tmp
git clone https://github.com/jpat-12/CoT-Generation-Broadcast.git
cd CoT-Generation-Broadcast
chmod +x centos.sh
./centos.sh
```

Then open Node-RED at `http://localhost:1880`, import `Node-Red-Flow.json`, and fill in:

- the **Request File** address: `http://127.0.0.1/COT-BROADCAST.xml`
- your TAK Server's address and port, and the `Survey123` certificate that the installer made

## Run it

```bash
cd /opt/cot-gen
./script.sh
```

Leave it running, with Node-RED running at the same time. Press Ctrl+C to stop.

## If something goes wrong

1. **The download is empty or is a web page:** the Google Sheet isn't shared by link, or the file ID is wrong.
2. **Wrong data:** the "Event" sheet must be the first one on the left in Google Sheets.
3. **TAK Server refuses the connection:** check that the certificate files aren't 0 KB, which happens when a password
   was mistyped. To make them again:

   ```bash
   cd /opt/tak/certs/files
   openssl pkcs12 -clcerts -nokeys -in Survey123.p12 -out Survey123.cert.pem
   openssl pkcs12 -nocerts -nodes -in Survey123.p12 -out Survey123.key.pem
   ```

4. **Error 403 on `COT-BROADCAST.xml`:** only the machine itself may read that file, so Node-RED must run on it.
5. **No errors, but nothing on the map:** check that Node-RED answers at `http://localhost:1880`.

## Icons

Get the matching map icons from [TAK-ICONS](https://github.com/jpat-12/TAK-ICONS). `iconset/iconset-gen.sh` is the
older way to build an iconset from a folder of images. Run it as root.

[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/jpat)
