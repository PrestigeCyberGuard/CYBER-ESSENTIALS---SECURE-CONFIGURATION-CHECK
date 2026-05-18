# CYBER-ESSENTIALS---SECURE-CONFIGURATION-CHECK
Checks Windows is securely configured per CE requirements
# ============================================================
#  CYBER ESSENTIALS - SECURE CONFIGURATION CHECK
#  Checks Windows is securely configured per CE requirements
# ============================================================
#
#  HOW TO RUN THIS SCRIPT (step by step):
#
#  1. Press the Windows key on your keyboard
#  2. Type: PowerShell
#  3. RIGHT-click on "Windows PowerShell" in the results
#  4. Click "Run as administrator"
#  5. Click "Yes" if a blue box asks for permission
#  6. In the black/blue window, paste the following line
#     and press Enter:
#
#     Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
#
#  7. Then paste the rest of this script and press Enter
#
#  NOTE: This script is read-only. It checks your settings
#  but does not make any changes to your machine.
#
# ============================================================

Write-Host ""
Write-Host "=====================================================" -ForegroundColor Cyan
Write-Host "  CYBER ESSENTIALS - SECURE CONFIGURATION CHECK" -ForegroundColor Cyan
Write-Host "=====================================================" -ForegroundColor Cyan
Write-Host ""

# --- Check 1: Guest account status ---
Write-Host "CHECK 1: Guest account..." -ForegroundColor White

try {
    $guest = Get-LocalUser -Name "Guest" -ErrorAction Stop
    if ($guest.Enabled) {
        Write-Host "  [FAIL] Guest account is ENABLED" -ForegroundColor Red
        Write-Host "         Action needed: Disable the Guest account" -ForegroundColor Yellow
        Write-Host "         Run: Disable-LocalUser -Name 'Guest'" -ForegroundColor Yellow
        Write-Host "         Or go to: Computer Management > Local Users > Guest > Account is disabled" -ForegroundColor Yellow
    } else {
        Write-Host "  [PASS] Guest account is disabled" -ForegroundColor Green
    }
} catch {
    Write-Host "  [PASS] Guest account not found or already removed" -ForegroundColor Green
}

Write-Host ""

# --- Check 2: Inactive local user accounts ---
Write-Host "CHECK 2: Inactive local user accounts..." -ForegroundColor White

try {
    $allUsers = Get-LocalUser -ErrorAction Stop
    $inactiveFound = $false
    $cutoff = (Get-Date).AddDays(-90)

    foreach ($user in $allUsers) {
        if ($user.Enabled -and $user.Name -notin @("Administrator","Guest","DefaultAccount","WDAGUtilityAccount")) {
            if ($user.LastLogon -lt $cutoff -or $user.LastLogon -eq $null) {
                $lastLogon = if ($user.LastLogon) { $user.LastLogon.ToString("dd MMM yyyy") } else { "Never logged in" }
                Write-Host "  [WARN] Account '$($user.Name)' enabled but inactive (last logon: $lastLogon)" -ForegroundColor Yellow
                Write-Host "         Action needed: Disable or remove if no longer required" -ForegroundColor Yellow
                $inactiveFound = $true
            }
        }
    }

    if (-not $inactiveFound) {
        Write-Host "  [PASS] No obviously inactive enabled accounts found" -ForegroundColor Green
    }

    # List all enabled accounts for visibility
    Write-Host ""
    Write-Host "  Active local accounts on this machine:" -ForegroundColor Gray
    foreach ($user in ($allUsers | Where-Object { $_.Enabled })) {
        Write-Host "   - $($user.Name)" -ForegroundColor Gray
    }

} catch {
    Write-Host "  [WARN] Could not retrieve local user accounts" -ForegroundColor Yellow
}

Write-Host ""

# --- Check 3: Built-in Administrator account ---
Write-Host "CHECK 3: Built-in Administrator account..." -ForegroundColor White

try {
    $admin = Get-LocalUser -Name "Administrator" -ErrorAction Stop
    if ($admin.Enabled) {
        Write-Host "  [WARN] Built-in Administrator account is enabled" -ForegroundColor Yellow
        Write-Host "         Cyber Essentials recommends disabling the default Administrator account" -ForegroundColor Yellow
        Write-Host "         and using a named admin account instead" -ForegroundColor Yellow
        Write-Host "         Action needed: Disable-LocalUser -Name 'Administrator'" -ForegroundColor Yellow
    } else {
        Write-Host "  [PASS] Built-in Administrator account is disabled" -ForegroundColor Green
    }
} catch {
    Write-Host "  [PASS] Built-in Administrator account not found or renamed" -ForegroundColor Green
}

Write-Host ""

# --- Check 4: AutoPlay / AutoRun ---
Write-Host "CHECK 4: AutoPlay and AutoRun..." -ForegroundColor White

try {
    $autoRun = Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer" -Name "NoDriveTypeAutoRun" -ErrorAction SilentlyContinue
    $autoPlay = Get-ItemProperty -Path "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\AutoplayHandlers" -Name "DisableAutoplay" -ErrorAction SilentlyContinue

    if ($autoRun -and $autoRun.NoDriveTypeAutoRun -ge 181) {
        Write-Host "  [PASS] AutoRun is disabled via Group Policy" -ForegroundColor Green
    } elseif ($autoPlay -and $autoPlay.DisableAutoplay -eq 1) {
        Write-Host "  [PASS] AutoPlay is disabled" -ForegroundColor Green
    } else {
        Write-Host "  [WARN] AutoPlay/AutoRun may be enabled" -ForegroundColor Yellow
        Write-Host "         AutoRun can allow malicious USB drives to execute automatically" -ForegroundColor Yellow
        Write-Host "         Action needed: Settings > Bluetooth & devices > AutoPlay > turn OFF" -ForegroundColor Yellow
    }
} catch {
    Write-Host "  [WARN] Could not determine AutoPlay status — check manually in Settings" -ForegroundColor Yellow
}

Write-Host ""

# --- Check 5: Password policy ---
Write-Host "CHECK 5: Local password policy..." -ForegroundColor White

try {
    $passPolicy = net accounts 2>$null
    $minLength = ($passPolicy | Select-String "Minimum password length").ToString() -replace "[^0-9]",""
    $maxAge = ($passPolicy | Select-String "Maximum password age").ToString() -replace "[^0-9]",""

    if ($minLength -ge 8) {
        Write-Host "  [PASS] Minimum password length: $minLength characters" -ForegroundColor Green
    } else {
        Write-Host "  [FAIL] Minimum password length is only $minLength characters" -ForegroundColor Red
        Write-Host "         Cyber Essentials requires passwords of at least 8 characters" -ForegroundColor Yellow
        Write-Host "         Action needed: Set minimum password length to 8 or more" -ForegroundColor Yellow
    }

    if ($maxAge -gt 0 -and $maxAge -le 365) {
        Write-Host "  [PASS] Maximum password age: $maxAge days" -ForegroundColor Green
    } else {
        Write-Host "  [WARN] Password expiry not configured or set to never expire" -ForegroundColor Yellow
        Write-Host "         Consider setting a maximum password age policy" -ForegroundColor Yellow
    }

} catch {
    Write-Host "  [WARN] Could not retrieve password policy — check Local Security Policy manually" -ForegroundColor Yellow
}

Write-Host ""

# --- Check 6: Screen lock / auto-lock timeout ---
Write-Host "CHECK 6: Screen lock timeout..." -ForegroundColor White

try {
    $lockTimeout = Get-ItemProperty -Path "HKCU:\Control Panel\Desktop" -Name "ScreenSaveTimeOut" -ErrorAction SilentlyContinue
    $lockEnabled = Get-ItemProperty -Path "HKCU:\Control Panel\Desktop" -Name "ScreenSaverIsSecure" -ErrorAction SilentlyContinue

    if ($lockTimeout -and [int]$lockTimeout.ScreenSaveTimeOut -le 900 -and $lockEnabled.ScreenSaverIsSecure -eq "1") {
        $mins = [math]::Round([int]$lockTimeout.ScreenSaveTimeOut / 60, 0)
        Write-Host "  [PASS] Screen locks after $mins minutes with password required" -ForegroundColor Green
    } elseif ($lockTimeout -and [int]$lockTimeout.ScreenSaveTimeOut -le 900) {
        Write-Host "  [WARN] Screen saver is set but may not require a password on resume" -ForegroundColor Yellow
        Write-Host "         Action needed: Settings > Accounts > Sign-in options > Require sign-in: When PC wakes" -ForegroundColor Yellow
    } else {
        Write-Host "  [WARN] Screen lock timeout not configured or set too long" -ForegroundColor Yellow
        Write-Host "         Action needed: Settings > Personalisation > Lock screen > Screen timeout" -ForegroundColor Yellow
        Write-Host "         Recommended: lock after 15 minutes or less" -ForegroundColor Yellow
    }
} catch {
    Write-Host "  [WARN] Could not determine screen lock settings — check manually in Settings" -ForegroundColor Yellow
}

Write-Host ""

# --- Check 7: Unnecessary Windows features ---
Write-Host "CHECK 7: Potentially unnecessary Windows features..." -ForegroundColor White

try {
    $riskyFeatures = @(
        @{ Name = "TelnetClient"; Label = "Telnet Client" },
        @{ Name = "TFTP"; Label = "TFTP Client" },
        @{ Name = "SMB1Protocol"; Label = "SMBv1 Protocol (legacy, insecure)" }
    )

    $foundFeature = $false
    foreach ($feature in $riskyFeatures) {
        $f = Get-WindowsOptionalFeature -Online -FeatureName $feature.Name -ErrorAction SilentlyContinue
        if ($f -and $f.State -eq "Enabled") {
            Write-Host "  [WARN] $($feature.Label) is enabled" -ForegroundColor Yellow
            Write-Host "         Action needed: Disable via Programs > Turn Windows features on or off" -ForegroundColor Yellow
            $foundFeature = $true
        }
    }

    if (-not $foundFeature) {
        Write-Host "  [PASS] No obviously unnecessary features detected" -ForegroundColor Green
    }
} catch {
    Write-Host "  [WARN] Could not scan Windows features — check manually if required" -ForegroundColor Yellow
}

Write-Host ""
Write-Host "=====================================================" -ForegroundColor Cyan
Write-Host "  SUMMARY" -ForegroundColor Cyan
Write-Host "=====================================================" -ForegroundColor Cyan
Write-Host ""
Write-Host "  Cyber Essentials requires:" -ForegroundColor White
Write-Host "   - Guest and default accounts disabled or removed" -ForegroundColor White
Write-Host "   - Inactive accounts removed or disabled" -ForegroundColor White
Write-Host "   - Strong password policy enforced (min 8 characters)" -ForegroundColor White
Write-Host "   - AutoPlay and AutoRun disabled" -ForegroundColor White
Write-Host "   - Screen lock configured and password-protected" -ForegroundColor White
Write-Host "   - Unnecessary software and features removed" -ForegroundColor White
Write-Host ""
Write-Host "  If any check above shows [FAIL] or [WARN]," -ForegroundColor White
Write-Host "  address it before your Cyber Essentials assessment." -ForegroundColor White
Write-Host ""
Write-Host "  Need help? Contact Prestige Cyber Guard:" -ForegroundColor White
Write-Host "  hello@prestigecyberguard.co.uk" -ForegroundColor Cyan
Write-Host "  www.prestigecyberguard.co.uk" -ForegroundColor Cyan
Write-Host ""
