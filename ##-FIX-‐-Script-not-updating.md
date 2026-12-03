If you have already uploaded the updated file to GitHub, but downloading it still serves the old version, this is almost always caused by the **GitHub CDN cache (`raw.githubusercontent.com`)**, which often caches changes for **3 to 5 minutes** – or because the upload was committed to a different branch or path.

With these quick steps, you can bypass the cache immediately and verify within seconds which version is actually being downloaded:

### 1. Force Download with a Cache-Buster (`?t=...`)
Append a timestamp (`?t=$(Get-Date -UFormat %s)`) to the URL. This forces GitHub's CDN to serve the newly uploaded file immediately without using a cached copy:

```powershell
cd ~
Remove-Item "$env:USERPROFILE\Downloads\rt950_complete_setup_backup_flash.ps1" -Force -ErrorAction SilentlyContinue
Invoke-WebRequest -Uri "[https://raw.githubusercontent.com/VANTRIX-CODE/DN9ZH-RT950Pro/main/rt950_complete_setup_backup_flash.ps1?t=$(Get-Date](https://raw.githubusercontent.com/VANTRIX-CODE/DN9ZH-RT950Pro/main/rt950_complete_setup_backup_flash.ps1?t=$(Get-Date) -UFormat %s)" -OutFile "$env:USERPROFILE\Downloads\rt950_complete_setup_backup_flash.ps1" -Headers @{"Cache-Control"="no-cache"}