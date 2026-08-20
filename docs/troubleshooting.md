# Troubleshooting Notes

This lab included real troubleshooting, not only configuration.

## 1. VirtualBox could not start the virtual machine

**Issue:** `VERR_NEM_VM_CREATE_FAILED`

**Cause:** Windows virtualization features conflicted with VirtualBox.

**Resolution:** Disabled Windows Memory Integrity and Hyper-V platform features, then restarted the host computer.

## 2. Windows Server boot problems

**Issue:** Boot failures occurred with a modern Windows Server ISO.

**Cause:** The installed VirtualBox version was outdated.

**Resolution:** Updated VirtualBox and repeated the installation.

## 3. Incorrect server role selected

**Issue:** The Active Directory prerequisite check failed.

**Cause:** Active Directory Certificate Services (AD CS) was selected instead of Active Directory Domain Services (AD DS).

**Resolution:** Reviewed the prerequisite-check message, removed the incorrect role, and installed AD DS.

## 4. Domain join failed

**Issue:** `CLIENT01` could not join `corp.lab`.

**Investigation:**

1. Tested basic connectivity with `ping`.
2. Checked DNS resolution with `nslookup`.
3. Compared the VirtualBox network settings.

**Cause:** `CLIENT01` was configured with NAT instead of the same Internal Network as `DC01`.

**Resolution:** Moved the client adapter to the correct Internal Network and repeated the domain join.

## 5. GPO appeared not to work in Windows 11 Settings

**Issue:** A policy applied at the registry level but was not clearly enforced in the modern Windows 11 Settings interface.

**Resolution:** Used `gpresult /r` to verify that the GPO had applied. The issue was a difference between legacy Group Policy templates and the newer Windows interface, rather than a configuration failure.

## 6. Mapped drive did not immediately appear in File Explorer

**Issue:** The mapped drive policy appeared missing in File Explorer.

**Resolution:** Used `net use` to confirm that the underlying drive mapping was active. This showed that the policy worked even though the user interface had not refreshed.

## Key Lesson

I used a layered troubleshooting approach: verify connectivity first, then DNS, domain membership, GPO application, and finally the user interface. This avoids guessing and helps isolate the actual cause.
