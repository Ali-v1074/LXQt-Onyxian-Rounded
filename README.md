<img width="1280" height="640" alt="Onyxian-Rounded" src="https://github.com/user-attachments/assets/9f34944b-9f6b-410d-a87b-ec1e1c3c4166" />

# Onyxian-Rounded LXQt Theme

## Installation Instructions

### 1. Install Theme and Color Palettes

Move the `themes` and `palettes` folders to the following path: `~/.local/share/lxqt/`

### 2. Enable the Theme
* Enable the theme using `lxqt-config-appearance`.
* Restart `lxqt-panel` using the command `lxqt-qdbus restart panel` or from the Session Settings.

---

### Panel Configuration Guidelines

To ensure the theme displays properly, please configure your panel with the following settings:

- **Panel Size:** Set the panel size to at least **63px**, regardless of its position (**top, bottom, left, or right**).
- **Icon Size:** Set the panel icon size to **22px**.

> **Note:** Setting the panel size or icon size below the recommended values may cause the panel to appear compressed. Additionally, if you change the panel orientation from horizontal (top or bottom) to vertical (left or right), or vice versa, restart `lxqt-panel` for the theme to display correctly. You can restart it using `lxqt-qdbus restart panel` or through **Session Settings**.

**Additional Recommended Adjustments:**

- **Task Manager:** Set the width to **47px or 49px** and the height to **45px**. Also, select **Only icon** instead of **Icon and text**.
- **Status Notifier:** Hide unnecessary icons to save panel space and maintain a clean, uncluttered appearance.

---

## Requirements

* **Kvantum Engine:** Specifically required.
  > **Note:** Make sure the following settings are configured in **Kvantum Manager**:
  > * Set **Layout spacing** and **Layout margin** to **4px**.
  > * It is recommended to set **Tooltip delay** to **1000 ms**.
  > 
  > <details>
  > <summary>View Kvantum Settings Screenshot</summary>
  > 
  > <img width="860" height="953" alt="image" src="https://github.com/user-attachments/assets/80c9f0c7-c9ce-4df3-89c1-94109ee0fa66" />
  > 
  > </details>

* **Font:** Make sure `Noto Sans` is selected in the LXQt Appearance settings (`lxqt-config-appearance`).

* **Wallpaper:** A solid black wallpaper is required to ensure the panel border is clearly visible. You can use the default wallpaper bundled with the theme.

---

## Screenshots

<details>
<summary>LXQt Panel</summary>

<img width="1920" height="1080" alt="1" src="https://github.com/user-attachments/assets/5d4f3474-34b0-4682-ae68-795abc9aebec" />

</details>

<details>
<summary>Fancy Menu</summary>

<img width="631" height="714" alt="3" src="https://github.com/user-attachments/assets/e6cf6e2d-fa0c-471b-a887-e30731f7845c" />

</details>

<details>
<summary>Wing Menu</summary>

<img width="715" height="736" alt="4" src="https://github.com/user-attachments/assets/f285f50d-17cc-4cb7-9fd9-9d94550de580" />

</details>

<details>
<summary>LXQt Runner</summary>

<img width="552" height="498" alt="3" src="https://github.com/user-attachments/assets/4aef8f4e-5729-4ea4-8ba9-08033989d97b" />

</details>

<details>
<summary>Plugins</summary>

<img width="407" height="542" alt="4" src="https://github.com/user-attachments/assets/9adeb9fd-c263-478e-9c3f-13aae84f4ea2" />

</details>

<details>
<summary>LXQt Notifications</summary>

<img width="359" height="329" alt="5" src="https://github.com/user-attachments/assets/08a6e4c1-9696-4c1b-ae38-01a13662e273" />

</details>

<details>
<summary>LXQt Leave</summary>

<img width="679" height="610" alt="6" src="https://github.com/user-attachments/assets/5d8c01a5-2590-4888-9c04-2b6fe0cf498f" />

</details>
