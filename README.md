# plesk-brotli-incompatibility-fix
Fix for Nginx/Brotli crash after Plesk update via Performance Booster
Technical Note: Incompatibility between Plesk Performance Booster and Nginx (Brotli Module)
1. Introduction
This document describes a critical failure observed in Plesk Obsidian environments after performing a system recovery or applying recent updates. The conflict arises from the Performance Booster extension, which injects Brotli compression directives that are no longer compatible with the updated Nginx binary provided by Plesk.

2. Problem Statement
After restoring a server from a recovery point or completing a core update, the web server (Nginx) fails to start. The system logs report an "unknown directive" or a segmentation fault related to the Brotli module, even if the module was previously functional.

Error Context:
Trigger: System restoration followed by an automated Plesk micro-update.

System Impact: Total downtime of the web service (Nginx).

Conflict Source: The Performance Booster extension.

3. Root Cause Analysis
The Performance Booster extension optimizes server performance by injecting specific configuration snippets into the Nginx pipeline, including Brotli compression.

The failure occurs because:

Binary Mismatch: Recent Plesk updates have upgraded Nginx to versions where the Brotli module is handled differently (either as a dynamic module or with deprecated directives).

Hardcoded Injections: The Performance Booster extension continues to inject legacy Brotli configurations into /etc/nginx/conf.d/ or virtual host includes.

Core Incompatibility: When Nginx attempts to parse these injected directives from the extension, it encounters a syntax or compatibility error with its current binary version, preventing the service from initializing.

4. Final Solution and Resolution
Contrary to standard troubleshooting (like manual config editing), the definitive solution is the deactivation of the offending extension.

Recovery Steps:
Access via CLI: Since the web interface may be unresponsive or Nginx is down, access the server via SSH.

Identify Extension: Confirm the presence of the performance-booster extension.

Disable/Remove Extension:

Bash
plesk bin extension --disable performance-booster
Configuration Repair: Once the extension is disabled, it stops injecting the incompatible Brotli directives. Regenerate the web server configuration to clean up the environment:

Bash
plesk sbin httpdmng --reconfigure-all
Service Restart: Start Nginx to restore all hosted sites.

Bash
systemctl restart nginx
5. Conclusion
The current version of the Performance Booster extension in Plesk contains an architectural conflict with the latest Nginx updates regarding Brotli management. Disabling the extension is the only reliable method to restore service stability and ensure compatibility with the new server environment.

6. Recommendations
Avoid re-enabling Performance Booster until a patch is officially released by the extension developers.

If Brotli compression is required, it is recommended to implement it manually through standard Nginx modules that are native to the current OS distribution (e.g., AlmaLinux/Plesk core).

Markdown
# Incident Report: Nginx/Brotli Critical Failure after Plesk Update

## 1. Executive Summary
This paper documents a critical service disruption observed in **Plesk Obsidian** environments (specifically on **AlmaLinux**) following a system restoration from a recovery point. The conflict is rooted in a version mismatch between the **Performance Booster** extension and the updated Nginx binary provided by the latest Plesk core updates.

## 2. Problem Description
Upon restoring a server to a previous state, or following an automated update post-recovery, the Nginx service fails to initialize. This results in global downtime for all hosted websites.

### Symptoms:
*   **Service Status:** `nginx.service: Main process exited, code=exited, status=1/FAILURE`.
*   **Error Logs:** `[emerg] unknown directive "brotli"` or `[emerg] "brotli" directive is not allowed here`.
*   **System State:** The Plesk interface may remain accessible, but web delivery is completely halted.

## 3. Environment Details
*   **Control Panel:** Plesk Obsidian (Latest Versions).
*   **Operating System:** AlmaLinux 9.x / RHEL based.
*   **Web Server:** Nginx (Reverse Proxy mode).
*   **Affected Extension:** Performance Booster.

## 4. Root Cause Analysis
The investigation revealed that the **Performance Booster** extension automatically injects Brotli compression configurations to optimize site delivery. 

The failure occurs due to:
1.  **Incompatible Injection:** The extension injects Brotli directives into the Nginx configuration files (typically in `/etc/nginx/conf.d/`).
2.  **Binary Evolution:** Recent Nginx updates in the Plesk repository have changed how modules are loaded or have deprecated specific directive syntax used by the extension.
3.  **Bootstrap Block:** Because the extension's code is persistent in the configuration directory, Nginx fails the syntax check during startup, preventing the server from coming online.

## 5. The Solution
Unlike general troubleshooting steps for Brotli, the resolution does not require manual editing of configuration files or reinstalling modules. 

**The definitive fix is the deactivation of the Performance Booster extension.**

### Step-by-Step Recovery:

1.  **Access the server via SSH.**
2.  **Disable the conflicting extension:**
    ```bash
    plesk bin extension --disable performance-booster
    
Regenerate the web server configuration:
This command removes the incompatible injected lines and restores a clean Nginx configuration.

Bash
plesk sbin httpdmng --reconfigure-all

4.  **Restart the services:**
    ```bash
    systemctl restart nginx
    
6. Conclusion & Recommendations
The Performance Booster extension is currently incompatible with the Nginx delivery method in the latest Plesk environments after a recovery process.

Action: Keep the extension disabled until an official patch is released by the Plesk team.

Alternative: If Brotli is strictly required, it should be configured manually following the native Nginx module documentation for AlmaLinux, avoiding the use of the automated extension.

Author: kuvo.pe
Status: Resolved / Documented
Date: May 2026
