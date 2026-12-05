# Retro Brutalist — Home Assistant Theme

A sharp, 1970s/80s industrial control-panel & Swiss utility instrumentation theme for Home Assistant — with **zero border-radius**, **2px hard ink borders**, **4px solid offset shadows**, and full **Light** (*Drafting Putty & Signal Cobalt*) + **Dark** (*Oscilloscope Slate & Amber Phosphor*) modes.

Works with all native Home Assistant cards and custom cards (including `Prepaid Power Tracker`) with **no `card-mod` required**.

## Installation via HACS

1. Ensure your Home Assistant `/config/configuration.yaml` loads themes:
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```
2. Open **HACS → ⋮ (top-right) → Custom repositories**.
3. Add `https://github.com/barendbotes/ha-retro-brutalist-theme` with category **Theme**.
4. Install **Retro Brutalist Theme** and either restart Home Assistant or run the **`frontend.reload_themes`** action in **Developer Tools → Actions**.
5. Open your **Profile** (bottom-left) → **Theme** → select **Retro Brutalist** (choose **Light** or **Dark** mode right below it!).
