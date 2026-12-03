## DE

Wenn du die aktualisierte Datei bereits auf GitHub hochgeladen hast, beim Herunterladen aber trotzdem noch die alte Version ankommt, liegt das fast immer am **GitHub-CDN-Cache (`raw.githubusercontent.com`)**, der Änderungen oft **3 bis 5 Minuten** lang zwischenspeichert – oder daran, dass der Upload in einen anderen Branch bzw. Pfad committet wurde.

Mit diesen schnellen Schritten umgehst du den Cache sofort und prüfst in Sekunden, welche Version tatsächlich heruntergeladen wird:

### 1. Download mit Cache-Buster (`?t=...`) erzwingen

Hänge einen Zeitstempel (`?t=$(Get-Date -UFormat %s)`) an die URL an. Dadurch zwingst du das GitHub-CDN, die frisch hochgeladene Datei sofort und ohne Zwischengespeichertes auszuliefern:

```powershell
cd ~
Remove-Item "$env:USERPROFILE\Downloads\rt950_complete_setup_backup_flash.ps1" -Force -ErrorAction SilentlyContinue
$ts = Get-Date -UFormat %s
Invoke-WebRequest -Uri "[https://raw.githubusercontent.com/VANTRIX-CODE/DN9ZH-RT950Pro/main/rt950_complete_setup_backup_flash.ps1?t=$ts](https://raw.githubusercontent.com/VANTRIX-CODE/DN9ZH-RT950Pro/main/rt950_complete_setup_backup_flash.ps1?t=$ts)" -OutFile "$env:USERPROFILE\Downloads\rt950_complete_setup_backup_flash.ps1" -Headers @{"Cache-Control"="no-cache"}
```

**Verifizierung:** Prüfe die heruntergeladene Datei direkt danach mit `Select-String -Path "$env:USERPROFILE\Downloads\rt950_complete_setup_backup_flash.ps1" -Pattern "FirmwareAction"` – wenn eine Zeile mit `$FirmwareAction` erscheint, wurde die aktuelle Datei erfolgreich heruntergeladen.

---

## EN

If a newer version of the file has already been uploaded to GitHub, but downloading it still serves the old version, this is almost always caused by the **GitHub CDN cache (`raw.githubusercontent.com`)**, which often caches changes for **3 to 5 minutes** – or because the upload was committed to a different branch or path.

With these quick steps, you can bypass the cache immediately and verify within seconds which version is actually being downloaded:

### 1. Force Download with a Cache-Buster (`?t=...`)

Append a timestamp (`?t=$(Get-Date -UFormat %s)`) to the URL. This forces GitHub's CDN to serve the newly uploaded file immediately without using a cached copy:

```powershell
cd ~
Remove-Item "$env:USERPROFILE\Downloads\rt950_complete_setup_backup_flash.ps1" -Force -ErrorAction SilentlyContinue
$ts = Get-Date -UFormat %s
Invoke-WebRequest -Uri "[https://raw.githubusercontent.com/VANTRIX-CODE/DN9ZH-RT950Pro/main/rt950_complete_setup_backup_flash.ps1?t=$ts](https://raw.githubusercontent.com/VANTRIX-CODE/DN9ZH-RT950Pro/main/rt950_complete_setup_backup_flash.ps1?t=$ts)" -OutFile "$env:USERPROFILE\Downloads\rt950_complete_setup_backup_flash.ps1" -Headers @{"Cache-Control"="no-cache"}
```

**Verification:** Check the downloaded file right afterward using `Select-String -Path "$env:USERPROFILE\Downloads\rt950_complete_setup_backup_flash.ps1" -Pattern "FirmwareAction"` – if a line containing `$FirmwareAction` appears, the updated file has been downloaded successfully.