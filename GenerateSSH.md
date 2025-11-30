# Option 1 — Convert `.ppk` to `.pem` and Use `.pem` on Windows

## Overview
If you downloaded a `.ppk` (PuTTY key) but want to use a `.pem` file for SSH, you can convert it using **PuTTYgen**.  
Windows supports `.pem` files directly in **PowerShell**, **Windows Terminal**, **Git Bash**, **WSL**, and even **CMD**.

`.ppk` is only required for PuTTY.  
For everything else, `.pem` works perfectly.

---

## How to Convert `.ppk` → `.pem` Using PuTTYgen

1. **Download and install PuTTY** from:  
   https://www.putty.org/

2. Open **PuTTYgen**  
   (Search in Start Menu for `puttygen.exe`)

3. Click **Load** and select your `.ppk` file.

4. (Optional) Add a passphrase if you want.  
   Leave it empty if you don’t want one.

5. Go to **Conversions → Export OpenSSH key**.

6. Save the file with a `.pem` extension  
   Example: `C:\intel\newdemo.pem`

---

## Set Permissions for the `.pem` File (Very Important)

SSH does not allow private keys that are readable by other users.  
So you MUST fix permissions on Windows before connecting.

### Steps:

1. Open **PowerShell as Administrator**
2. Run:

```powershell
icacls "C:\intel\newdemo.pem" /inheritance:r
icacls "C:\intel\newdemo.pem" /grant:r "$($env:USERNAME):(R)"

After Permission Fix we can ssh into server 

ssh -i "C:\intel\newdemo.pem" ubuntu@ec2-13-232-111-11.ap-south-1.compute.amazonaws.com
```
This is Just a demonstration in how to connect to SSH using PEM 


