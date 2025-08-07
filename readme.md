# MTN Blueprint Processor (Client-Only)

A single-file HTML tool to decode, clean, and re-encode Factorio blueprint strings for the [MTN Factorio Mod](https://mods.factorio.com/mod/MtnFortressAddons). No server or installation required—just open in any modern browser.

---

## 🚀 How to Use

1. **Save the HTML**  
   - Copy the entire contents of the provided `index.html` into a file on your machine.

2. **Open in Browser**  
   - Double-click `index.html` or drag it into your browser window.

3. **Step-by-Step**  
   1. **Paste Blueprint**  
      - In the **“Encoded Blueprint String”** box, paste your Factorio blueprint string (it starts with `0`).
   2. **Edit Chest Config**  
      - In the **“Chest Config (JSON)”** box, adjust rules for chest slot limits:
        ```json
        {
          "iron-chest":      { "removeDefault": 32 },
          "steel-chest":     { "removeDefault": 48, "overrides": { "38": 30 } }
        }
        ```
        - `removeDefault`: removes any `bar` property equal to this number.  
        - `overrides`: remaps specified old `bar` values to new limits.
   3. **Process**  
      - Click **Process Blueprint**.  
      - The **“Processed Output”** box will show your new encoded string, ready for import.

---

## ⚙️ How It Works

- **Pako.js** (via CDN) handles zlib inflate/deflate in the browser.  
- The script:
  1. **Extracts** the JSON from the Base64-zipped blueprint.  
  2. **Recursively cleans** entities per your JSON rules.  
  3. **Re-encodes** the cleaned data back into the blueprint string format.

---

## 📋 Prerequisites

- Any **modern browser** (Chrome, Firefox, Edge, Safari).  
- No internet needed after initial load (Pako is fetched via CDN).

---

## ❓ Troubleshooting

- **“Config JSON invalid”**  
  Check for trailing commas or mismatched braces in the config box.

- **Blank output / “Error”**  
  Ensure your blueprint string is complete and starts with `0`. Very short or malformed strings will trigger an error.

---

## 🔧 Customization & Tips (Advanced stuff)

- **Offline Use**  
  Download Pako locally and update the `<script>` tag to point at your copy.

- **Theme**  
  Tweak the embedded `<style>` section for different colors or fonts.

- **File I/O**  
  Add simple `<input type="file">` handlers to load/save blueprints and configs from disk.

---

Enjoy seamless migration of vanilla blueprints for your MNT-modded game! 🎉
