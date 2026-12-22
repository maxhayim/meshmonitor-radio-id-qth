<p align="center">
  <img src="docs/assets/logo.png" alt="Radio Identity + QTH Logo" width="200"/>
</p>

<p align="center">
  <a href="https://www.python.org/">
    <img src="https://img.shields.io/badge/Python-3.8%2B-blue" alt="Python Version">
  </a>
  <a href="https://opensource.org/licenses/MIT">
    <img src="https://img.shields.io/badge/License-MIT-green" alt="License">
  </a>
</p>

# 📟 Radio Identity + QTH

**Website:** [maxhayim.github.io/meshmonitor-radio-id-qth](https://maxhayim.github.io/meshmonitor-radio-id-qth/)

Radio Identity and QTH responder Script for [**MeshMonitor**](https://github.com/Yeraze/MeshMonitor), supporting **Ham, GMRS, CB, and Club** meshes over [**Meshtastic**](https://meshtastic.org/), [**MeshCore**](https://meshcore.io/), or any other mesh network MeshMonitor supports.

This repository contains:
- **mm_radio_id_qth.py** — the actual MeshMonitor Auto Responder script (runtime)
- **docs/** — GitHub Pages documentation (display only)

---

## What this does

This MeshMonitor Auto Responder script allows users to:

- Register a radio identity label:
  - **Ham** callsign
  - **GMRS** callsign (with optional unit suffix)
  - **CB** handle
  - **Club / role** identifier
- Request an **on-demand QTH response** via mesh message

When a user sends `!qth`, the script replies with:
- The sender’s saved identity label
- The sender’s **Maidenhead grid**
- Optional **distance and bearing** to the MeshMonitor station (if station coordinates are configured)

Design goals:
- On-demand only (no beaconing)
- Privacy-safe (only reports the requester’s own position)
- Works in mixed Ham / GMRS / CB environments

---

## Repository layout
<pre>
├── mm_radio_id_qth.py      # Runtime script used by MeshMonitor
├── docs/                  # GitHub Pages documentation
│   ├── index.html
│   └── index.js
└── README.md
</pre>
---

## IMPORTANT: Which file do I use?

### Use this file in MeshMonitor

mm_radio_id_qth.py

This is the **only file** MeshMonitor should execute.

### Do NOT run this file

docs/index.js

`index.js` only displays the script on a web page.

---

## Installing mm_radio_id_qth.py

The script must exist inside the MeshMonitor environment at:

/data/scripts/mm_radio_id_qth.py

Make it executable:

chmod +x mm_radio_id_qth.py

---

## MeshMonitor Auto Responder configuration

Create two Auto Responder rules.

### Rule 1 — Identity registration

Trigger regex:
^!id\s+(ham|gmrs|cb|club)\s+(.+)$

Action: Script  
Script path:
/data/scripts/mm_radio_id_qth.py

### Rule 2 — QTH response

Trigger regex:
^!qth$

Action: Script  
Script path:
/data/scripts/mm_radio_id_qth.py

---

## Example Triggers

!id ham <CALLSIGN>  
!id gmrs <CALLSIGN[-UNIT]>  
!id cb <HANDLE>  
!id club <CLUB_OR_ROLE>  
!qth

---

## Example usage

!id ham W1ABC  
!id gmrs WIBV123  
!id cb Wanderer  
!id club WanderClub  
!qth

---

## Maintenance / Reinstall (Advanced)

These steps are **only required** if you are:
- Upgrading to a newer version of the script
- Troubleshooting unexpected behavior
- Resetting stored identities

This is **not required** for normal operation.

---

### Disable Radio Identity + QTH Auto Responder in MeshMonitor

1. Open **MeshMonitor**
2. Go to **Info → Automation**
3. Under **Auto Responder**:
   - Disable any rules pointing to `mm_radio_id_qth.py`
4. (Optional) Remove Auto Responder rules for:
   - `^!id\s+(ham|gmrs|cb|club)\s+(.+)$`
   - `^!qth$`
5. Click **Save**

---

### Remove script and stored state (inside container)

Enter the MeshMonitor container:

docker exec -it meshmonitor sh

Remove the Radio Identity + QTH script:

rm -f /data/scripts/mm_radio_id_qth.py

Remove the stored identity database (this resets all saved identities):

rm -f /data/scripts/mm_radio_id_db.json

Exit the container:

exit

---

### Reinstall Radio Identity + QTH Script

1. Copy the updated `mm_radio_id_qth.py` back into:

/data/scripts/mm_radio_id_qth.py

2. Make the script executable:

chmod +x /data/scripts/mm_radio_id_qth.py

3. Recreate or re-enable the Auto Responder rules:
   - `^!id\s+(ham|gmrs|cb|club)\s+(.+)$`
   - `^!qth$`

4. Click **Save** in MeshMonitor

The script will automatically recreate its state file as users register identities.

---

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.  
Full license text: https://opensource.org/licenses/MIT

---

## Contributing

Pull requests are welcome. Open an issue first to discuss ideas or report bugs.</p>

---

## Acknowledgments

* MeshMonitor built by [Yeraze](https://github.com/Yeraze)
* Shout out to [South Dade GMRS Club](https://www.southdadegmrs.com/)

Discover other community-contributed scripts for MeshMonitor: https://meshmonitor.org/user-scripts.html

