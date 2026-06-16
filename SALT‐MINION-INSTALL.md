# SALT MINION

## Salt minion installl in windows
> install if there is already salt minion and install if there is no

```
# ==============================
# SALT MINION SILENT INSTALLER
# ==============================

$msiUrl = "https://drive.ecsfin.com.co/index.php/s/ybwGBTaDkTzBTP5/download"
$msiPath = "$env:TEMP\Salt-Minion.msi"

$programFilesPath = "C:\Program Files\Salt Project"
$programDataPath  = "C:\ProgramData\Salt Project"

# Salt Configuration
$master = "192.168.158.68"
$minionId = $env:COMPUTERNAME

Write-Host "`n=============================="
Write-Host " SALT MINION INSTALLER"
Write-Host "=============================="
Write-Host "Master   : $master"
Write-Host "Minion ID: $minionId"
Write-Host ""

# Detect existing installation
$existing = Get-WmiObject Win32_Product | Where-Object {
    $_.Name -like "*Salt Minion*"
}

if ($existing) {
    Write-Host "[+] Existing Salt Minion detected. Reinstalling..." -ForegroundColor Yellow

    try {
        $existing.Uninstall() | Out-Null
        Start-Sleep -Seconds 10
    }
    catch {
        Write-Host "[!] Failed to uninstall existing Salt Minion." -ForegroundColor Red
    }
}

Write-Host "[+] Cleaning old Salt directories..."

if (Test-Path $programFilesPath) {
    Remove-Item $programFilesPath -Recurse -Force -ErrorAction SilentlyContinue
}

if (Test-Path $programDataPath) {
    Remove-Item $programDataPath -Recurse -Force -ErrorAction SilentlyContinue
}

Write-Host "[+] Downloading Salt Minion installer..."

try {
    Invoke-WebRequest -Uri $msiUrl -OutFile $msiPath -UseBasicParsing
}
catch {
    Write-Host "[!] Failed to download installer." -ForegroundColor Red
    exit 1
}

Write-Host "[+] Installing Salt Minion silently..."

$arguments = "/i `"$msiPath`" /quiet /norestart MASTER=$master MINION_ID=$minionId"

$process = Start-Process msiexec.exe `
    -ArgumentList $arguments `
    -Wait `
    -PassThru

if ($process.ExitCode -ne 0) {
    Write-Host "[!] Installation failed. Exit Code: $($process.ExitCode)" -ForegroundColor Red
    exit 1
}

Start-Sleep -Seconds 10

Write-Host "[+] Starting Salt Minion service..."

try {
    Set-Service -Name "salt-minion" -StartupType Automatic -ErrorAction SilentlyContinue
    Start-Service -Name "salt-minion" -ErrorAction SilentlyContinue
}
catch {
    Write-Host "[!] Unable to start Salt Minion service." -ForegroundColor Yellow
}

Write-Host "`n=============================="
Write-Host " INSTALLATION COMPLETE"
Write-Host "=============================="
Write-Host "Master   : $master"
Write-Host "Minion ID: $minionId"

# Display service status
Get-Service salt-minion -ErrorAction SilentlyContinue | Select-Object Name, Status
```

> Install if saltminion is absent
```
# ==============================
# SALT MINION SILENT INSTALLER
# ==============================

$msiUrl = "https://drive.ecsfin.com.co/index.php/s/ybwGBTaDkTzBTP5/download"
$msiPath = "$env:TEMP\Salt-Minion.msi"

$programFilesPath = "C:\Program Files\Salt Project"
$programDataPath  = "C:\ProgramData\Salt Project"

# Salt Configuration
$master = "192.168.158.68"
$minionId = $env:COMPUTERNAME

Write-Host "`n=============================="
Write-Host " SALT MINION INSTALLER"
Write-Host "=============================="
Write-Host "Master   : $master"
Write-Host "Minion ID: $minionId"
Write-Host ""

# ==============================
# CHECK IF ALREADY RUNNING
# ==============================
$saltService = Get-Service -Name "salt-minion" -ErrorAction SilentlyContinue

if ($saltService -and $saltService.Status -eq "Running") {
    Write-Host "[+] Salt Minion is already installed and running." -ForegroundColor Green
    Write-Host "[+] Skipping installation..." -ForegroundColor Yellow
    Write-Host "Service Status : $($saltService.Status)"
    Write-Host "Master        : $master"
    Write-Host "Minion ID     : $minionId"
    exit 0
}

Write-Host "[+] Salt Minion not running or not installed. Proceeding with setup..."

# ==============================
# CLEAN OLD INSTALLATION
# ==============================

$existing = Get-WmiObject Win32_Product | Where-Object {
    $_.Name -like "*Salt Minion*"
}

if ($existing) {
    Write-Host "[+] Existing Salt Minion detected. Uninstalling..." -ForegroundColor Yellow

    try {
        $existing.Uninstall() | Out-Null
        Start-Sleep -Seconds 10
    }
    catch {
        Write-Host "[!] Failed to uninstall existing Salt Minion." -ForegroundColor Red
    }
}

Write-Host "[+] Cleaning old Salt directories..."

if (Test-Path $programFilesPath) {
    Remove-Item $programFilesPath -Recurse -Force -ErrorAction SilentlyContinue
}

if (Test-Path $programDataPath) {
    Remove-Item $programDataPath -Recurse -Force -ErrorAction SilentlyContinue
}

# ==============================
# DOWNLOAD INSTALLER
# ==============================

Write-Host "[+] Downloading Salt Minion installer..."

try {
    Invoke-WebRequest -Uri $msiUrl -OutFile $msiPath -UseBasicParsing
}
catch {
    Write-Host "[!] Failed to download installer." -ForegroundColor Red
    exit 1
}

# ==============================
# INSTALL SALT MINION
# ==============================

Write-Host "[+] Installing Salt Minion silently..."

$arguments = "/i `"$msiPath`" /quiet /norestart MASTER=$master MINION_ID=$minionId"

$process = Start-Process msiexec.exe `
    -ArgumentList $arguments `
    -Wait `
    -PassThru

if ($process.ExitCode -ne 0) {
    Write-Host "[!] Installation failed. Exit Code: $($process.ExitCode)" -ForegroundColor Red
    exit 1
}

Start-Sleep -Seconds 10

# ==============================
# START SERVICE
# ==============================

Write-Host "[+] Starting Salt Minion service..."

try {
    Set-Service -Name "salt-minion" -StartupType Automatic -ErrorAction SilentlyContinue
    Start-Service -Name "salt-minion" -ErrorAction SilentlyContinue
}
catch {
    Write-Host "[!] Unable to start Salt Minion service." -ForegroundColor Yellow
}

# ==============================
# FINAL STATUS
# ==============================

Write-Host "`n=============================="
Write-Host " INSTALLATION COMPLETE"
Write-Host "=============================="
Write-Host "Master   : $master"
Write-Host "Minion ID: $minionId"

Get-Service salt-minion -ErrorAction SilentlyContinue | Select-Object Name, Status
```