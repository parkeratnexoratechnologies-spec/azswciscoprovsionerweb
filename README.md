# AZSW Cisco Web Provisioning Server

A web provisioning server that lets you configure Cisco 7800 and 8800 Series phones running Enterprise Firmware for use with third-party SIP servers.

---

## Requirements / Prerequisites

- **Windows IIS** with CGI and PHP installed (recommended). Other web servers that support PHP and allow you to change the port to `6970` may also work.
- **An Asterisk server** using the Chan_SIP protocol. PJSIP will not work with this configuration.

---

## Getting Started

1. Open the directory where you want the provisioning server files to be stored, open Windows PowerShell in that directory, and run:

   ```powershell
   git clone https://github.com/parkeratnexoratechnologies-spec/azswciscoprovsionerweb.git
   ```

2. Open the cloned repository folder and edit `template.xml` in a code editor.
3. Replace every occurrence of `SERVERIP` with your Asterisk server's IP address. If your SIP server uses a port other than `5160`, change the `5160` entries in the file to your SIP port.
4. Open IIS Manager and create a new site pointing to the repository folder.
   - Make sure the protocol is **HTTP**.
   - Set the port to **6970**.
5. Save the site, then open [http://localhost:6970/provision.php](http://localhost:6970/provision.php).

   **Default login:** `admin`  
   **Default password:** `admin`

---

## Time Zone Format

When setting the time zone, use this format:

```text
Timezone Name Standard/Daylight Time
```

Do not include periods or braces.

## Scheduling Settings

You can also adjust the scheduling settings in the template:

- **Start time:** Use 24-hour time.
- **Active duration:** Set how many hours the schedule remains active.
- **Idle interval:** Set the idle time.

Example: Start at `07:00`, remain active for `16:00`, with an idle interval of `00:01`.

---

## Project

GitHub repository: [AZSW Cisco Provisioning Web](https://github.com/parkeratnexoratechnologies-spec/azswciscoprovsionerweb)

---

**Copyright © DevxMrParkerVE @ AZSW Technologies. All rights reserved.**
