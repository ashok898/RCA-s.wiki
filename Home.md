Welcome to the RCA-s wiki!


Azure VM auto-start and JIT access with Logic App and Automation
This guide documents a complete, reusable setup to start Azure VMs on-demand and grant Just-in-Time (JIT) access for RDP/SSH via a Logic App trigger and Azure Automation Runbook. It includes prerequisites, setup, RBAC, Defender for Cloud JIT configuration, the full runbook script, and ways to trigger without Azure Portal access.



Prerequisites and planning
	• Subscription and resource info: Subscription ID, target Resource Groups, Automation Account.
	• Modules in Automation Account: Az.Accounts, Az.Compute, Az.Security imported (updated to latest).
	• Managed identities: System-assigned identities enabled for both the Automation Account and the Logic App.
	• RBAC roles ready: Contributor and Reader as outlined below.
	• VM tags: Decide which VMs should auto-start (use tag AutoStart=True).

RBAC and identities
Logic app identity
	• Enable identity: Logic App → Settings → Identity → Turn on System assigned → Save.
	• Assign roles: 
		○ Subscription scope: Reader (allows metadata reads and job initiation context).
		○ Automation Account scope: Contributor (create jobs).
		○ VM resource group scope: Reader (optional, if your flow needs to enumerate VMs here).
Automation account identity
	• Confirm identity: Automation Account → Identity → System assigned enabled.
	• Assign roles: 
		○ VM resource group scope: Contributor (start VMs, request JIT).
		○ Optional: Subscription scope: Reader (broader read if needed across RGs).

Defender for Cloud JIT setup
	• Enable JIT: Defender for Cloud → Workload protections → Just-in-time VM access.
	• Register VMs: Add target VMs to JIT (RDP 3389 and SSH 22). 
		○ Baseline behavior: JIT enforces a Deny NSG rule; approvals inject a temporary higher-priority Allow rule for the approved window.
	• If VMs are not registered via portal, the runbook’s Start-AzJitNetworkAccessPolicy still works if Defender for Cloud JIT is available on the subscription and VM supports it.

Runbook creation and script
Create the runbook
	• Path: Automation Account → Runbooks → Create a runbook.
	• Name: AutoStart-VMs.
	• Type: PowerShell.
	• Publish: After adding the script below, publish (not draft).
Runbook script (final)
<#
.SYNOPSIS
    Start all Azure VMs tagged AutoStart=True and request JIT access for RDP and SSH.
.DESCRIPTION
    Connects with Automation Account Managed Identity, starts tagged VMs,
    and approves JIT access (ports 3389, 22) for a defined duration.
.NOTES
    Requires modules: Az.Accounts, Az.Compute, Az.Security

<#
.SYNOPSIS
    Start all Azure VMs with tag AutoStart=True and request JIT access for RDP and SSH.
.DESCRIPTION
    This runbook connects to Azure using the Automation Account’s Managed Identity,
    starts tagged VMs, and requests Just-in-Time access for ports 3389 (RDP) and 22 (SSH) for 2 hours.
.NOTES
    Requires: Az.Accounts, Az.Compute, Az.Security modules
#>
# -------------------------------
# CONFIGURATION SECTION
# -------------------------------
$SubscriptionId = "6dc04dce-61ca-4a0a-a008-d5a5e06b8b1a"
$TagName  = "AutoStart"
$TagValue = "True"
$JITDurationHours = 2
$PortsToRequest = @(3389, 22)  # RDP and SSH
# -------------------------------
# CONNECT TO AZURE
# -------------------------------
Write-Output "Connecting to Azure..."
Connect-AzAccount -Identity
Set-AzContext -SubscriptionId $SubscriptionId
# -------------------------------
# GET VMs BY TAG
# -------------------------------
Write-Output "Searching for VMs with tag $TagName=$TagValue..."
$vmList = Get-AzVM -Status | Where-Object {
    $_.Tags.ContainsKey($TagName) -and $_.Tags[$TagName] -eq $TagValue
}
if (-not $vmList -or $vmList.Count -eq 0) {
    Write-Output "No VMs found with tag $TagName=$TagValue"
    exit
}
# -------------------------------
# START VMs + APPROVE JIT ACCESS
# -------------------------------
foreach ($vm in $vmList) {
    $vmName = $vm.Name
    $rgName = $vm.ResourceGroupName
    $location = $vm.Location
    Write-Output "Starting VM: $vmName in Resource Group: $rgName"
    try {
        Start-AzVM -Name $vmName -ResourceGroupName $rgName -ErrorAction Stop
        Write-Output "Successfully started $vmName"
    }
    catch {
        Write-Error "Failed to start $vmName in $rgName. Error: $_"
        continue
    }
    # Build JIT port access request
    $portRequests = @()
    foreach ($port in $PortsToRequest) {
        $portRequests += @{
            PortNumber = $port
            Protocol = "*"
            AllowedSourceAddressPrefix = "*"  # Replace with your IP for tighter security
            MaxRequestAccessDuration = "PT${JITDurationHours}H"
        }
    }
    # Approve JIT access (creates Allow NSG rule above Deny)
    Write-Output "Approving JIT access for $vmName on ports: $($PortsToRequest -join ', ')"
    try {
        Start-AzJitNetworkAccessPolicy -ResourceGroupName $rgName `
            -Location $location `
            -VirtualMachineName $vmName `
            -Port $portRequests `
            -ErrorAction Stop
        Write-Output "JIT access approved for $vmName on ports: $($PortsToRequest -join ', ')"
    }
    catch {
        Write-Error "Failed to approve JIT access for $vmName. Error: $_"
    }
}
Write-Output "Runbook execution completed."


Logic app workflow
Create logic app
	• Path: Create a Logic App (Consumption) named StartVM-OnDemand.
Designer steps
	• Step 1 – Trigger: When an HTTP request is received.
		○ Method: POST only (no schema required).
		○ Copy the generated URL for use in PowerShell/Postman.
	• Step 2 – Action: Azure Automation → Create job.
		○ Connection: Use Logic App’s Managed Identity.
		○ Subscription: 6dc04dce-61ca-4a0a-a008-d5a5e06b8b1a.
		○ Resource group: AVD-W365-AE.
		○ Automation account: autostart-vms.
		○ Runbook name: AutoStart-VMs.
		○ Wait for job: False.
		○ Parameters: Leave empty (script is parameterless).
	• Step 3 – Optional response: Response.
		○ Status code: 200.
		○ Body: 
{
  "status": "success",
  "message": "VMs started and JIT access granted.",
  "timestamp": "@{utcNow()}"
}
Logic app RBAC validation
	• Check: Logic App identity assigned roles above and connection created with Managed Identity.
	• Run history: Ensure Create job shows Succeeded and returns jobId.

Tagging VMs for auto-start
	• VMs → Tags: Add tag to all intended VMs. 
		○ Key: AutoStart
		○ Value: True
	• Verify: Get-AzVM -Status lists these VMs and script finds them.

Triggering and testing
Trigger with PowerShell
# Replace with your Logic App POST URL (from trigger)
$logicAppUrl = "<your-logicapp-url>"
Invoke-RestMethod -Method Post -Uri $logicAppUrl
Trigger with curl
curl -X POST "<your-logicapp-url>"
Validate outcomes
	• Automation jobs: Automation Account → Jobs → Job created by Logic App.
	• VM status: VM transitions Stopped → Running.
	• JIT approvals: Defender for Cloud → JIT → VM shows Approved for ports 3389/22.
	• NSG rules: Temporary Allow inbound rule above Deny during the window.
	• Connectivity: RDP/SSH using VM’s public IP works within JIT window.

Troubleshooting checklist
	• BadRequest on Create job:
		○ Runbook name mismatch: Must exactly match AutoStart-VMs.
		○ Connection auth: Ensure Managed Identity connection and valid roles.
		○ Runbook state: Must be Published.
	• VM not starting:
		○ Automation identity permissions: Contributor on VM’s resource group.
		○ Tag missing: AutoStart=True not present.
		○ Module versions: Az modules imported and up to date.
	• RDP blocked:
		○ JIT window active: Confirm Approved status and duration not expired.
		○ Source IP match: If $AllowedSource is not "*", ensure your public IP matches.
		○ Windows firewall: RDP allowed on the VM OS.
	• GET vs POST error on Logic App:
		○ Use POST method; browsers send GET (will be rejected).

Optional enhancements
	• Restrict JIT source: Set $AllowedSource to your public IP or pass from Logic App trigger as a parameter.
	• Audit logging: Add runbook logs to Log Analytics Workspace for job output and approvals.
	• Dashboard button: Create Azure Portal dashboard tile that triggers the Logic App (custom link).
	• Scheduled runs: Add a recurrence trigger for predefined startup windows.

Quick RCS summary
	• Root cause addressed: Manual portal dependency for VM startup and secure access.
	• Change implemented: Logic App → Automation Runbook flow to auto-start tagged VMs and approve JIT access.
	• Solution: Parameterless, identity-based runbook using Start-AzVM and Start-AzJitNetworkAccessPolicy; Logic App HTTP POST endpoint to trigger on demand.
	• Outcome: Self-service, audited, time-bound access with reduced exposure and no portal reliance.
If you want this packaged as a Markdown file for your repo or need a variant with IP restriction and parameterized inputs, I can tailor it immediately.


To trigger logic app

 Invoke-RestMethod -Method Post -Uri "[https://prod-30.austriaeast.logic.azure.com:443/workflows/5919587ab3684427a4545a70cda16662/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=Bb-zJdFLVp7oZu2C1n06M2IfVJz0NNDf-NOOPPx7-lw](https://prod-30.austriaeast.logic.azure.com/workflows/5919587ab3684427a4545a70cda16662/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=Bb-zJdFLVp7oZu2C1n06M2IfVJz0NNDf-NOOPPx7-lw)"





<#
.SYNOPSIS
    Start all Azure VMs with tag AutoStart=True and request JIT access for RDP and SSH.
.DESCRIPTION
    This runbook connects to Azure using the Automation Account’s Managed Identity,
    starts tagged VMs, and requests Just-in-Time access for ports 3389 (RDP) and 22 (SSH) for 2 hours.
.NOTES
    Requires: Az.Accounts, Az.Compute, Az.Security modules
#>
# -------------------------------
# CONFIGURATION SECTION
# -------------------------------
$SubscriptionId = "6dc04dce-61ca-4a0a-a008-d5a5e06b8b1a"
$TagName  = "AutoStart"
$TagValue = "True"
$JITDurationHours = 2
$PortsToRequest = @(3389, 22)  # RDP and SSH
# -------------------------------
# CONNECT TO AZURE
# -------------------------------
Write-Output "Connecting to Azure..."
Connect-AzAccount -Identity
Set-AzContext -SubscriptionId $SubscriptionId
# -------------------------------
# GET VMs BY TAG
# -------------------------------
Write-Output "Searching for VMs with tag $TagName=$TagValue..."
$vmList = Get-AzVM -Status | Where-Object {
    $_.Tags.ContainsKey($TagName) -and $_.Tags[$TagName] -eq $TagValue
}
if (-not $vmList -or $vmList.Count -eq 0) {
    Write-Output "No VMs found with tag $TagName=$TagValue"
    exit
}
# -------------------------------
# START VMs + APPROVE JIT ACCESS
# -------------------------------
foreach ($vm in $vmList) {
    $vmName = $vm.Name
    $rgName = $vm.ResourceGroupName
    $location = $vm.Location
    Write-Output "Starting VM: $vmName in Resource Group: $rgName"
    try {
        Start-AzVM -Name $vmName -ResourceGroupName $rgName -ErrorAction Stop
        Write-Output "Successfully started $vmName"
    }
    catch {
        Write-Error "Failed to start $vmName in $rgName. Error: $_"
        continue
    }
    # Build JIT port access request
    $portRequests = @()
    foreach ($port in $PortsToRequest) {
        $portRequests += @{
            PortNumber = $port
            Protocol = "*"
            AllowedSourceAddressPrefix = "*"  # Replace with your IP for tighter security
            MaxRequestAccessDuration = "PT${JITDurationHours}H"
        }
    }
    # Approve JIT access (creates Allow NSG rule above Deny)
    Write-Output "Approving JIT access for $vmName on ports: $($PortsToRequest -join ', ')"
    try {
        Start-AzJitNetworkAccessPolicy -ResourceGroupName $rgName `
            -Location $location `
            -VirtualMachineName $vmName `
            -Port $portRequests `
            -ErrorAction Stop
        Write-Output "JIT access approved for $vmName on ports: $($PortsToRequest -join ', ')"
    }
    catch {
        Write-Error "Failed to approve JIT access for $vmName. Error: $_"
    }
}
Write-Output "Runbook execution completed."




































Auto Stop vm




<#
.SYNOPSIS
    Stop all Azure VMs tagged AutoStart=True.
.DESCRIPTION
    Connects to Azure using the Automation Account’s Managed Identity,
    finds all VMs with the tag AutoStart=True, and stops them if they are running.
.NOTES
    Requires: Az.Accounts, Az.Compute modules
#>
# -------------------------------
# CONFIGURATION
# -------------------------------
$SubscriptionId = "6dc04dce-61ca-4a0a-a008-d5a5e06b8b1a"  # update if needed
$TagName  = "AutoStop"
$TagValue = "True"
# -------------------------------
# CONNECT
# -------------------------------
Write-Output "Connecting to Azure with Managed Identity..."
Connect-AzAccount -Identity | Out-Null
Set-AzContext -SubscriptionId $SubscriptionId | Out-Null
# -------------------------------
# DISCOVER VMs BY TAG
# -------------------------------
Write-Output "Locating VMs with tag $TagName=$TagValue..."
$vmList = Get-AzVM -Status | Where-Object {
    $_.Tags.ContainsKey($TagName) -and $_.Tags[$TagName] -eq $TagValue
}
if (-not $vmList -or $vmList.Count -eq 0) {
    Write-Output "No VMs found with tag $TagName=$TagValue."
    return
}
# -------------------------------
# STOP VMs
# -------------------------------
foreach ($vm in $vmList) {
    $vmName  = $vm.Name
    $rgName  = $vm.ResourceGroupName
    $powerState = $vm.PowerState
    Write-Output "Processing VM: $vmName (State: $powerState)"
    if ($powerState -eq "VM running") {
        Write-Output "Stopping VM: $vmName..."
        try {
            Stop-AzVM -Name $vmName -ResourceGroupName $rgName -Force -ErrorAction Stop
            Write-Output "Stopped: $vmName"
        }
        catch {
            Write-Error "Failed to stop $vmName in $rgName. Error: $_"
        }
    }
    else {
        Write-Output "VM already stopped: $vmName"
    }
}
Write-Output "Runbook completed."






Invoke-RestMethod -Method Post -Uri "[https://prod-29.australiaeast.logic.azure.com:443/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA](https://prod-29.australiaeast.logic.azure.com/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA)"






















"[https://prod-29.australiaeast.logic.azure.com:443/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA](https://prod-29.australiaeast.logic.azure.com/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA)"






Invoke-RestMethod -Method Post -Uri "[https://prod-29.australiaeast.logic.azure.com:443/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA](https://prod-29.australiaeast.logic.azure.com/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA)"


Invoke-RestMethod -Method Post -Uri "[https://prod-29.australiaeast.logic.azure.com:443/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA](https://prod-29.australiaeast.logic.azure.com/workflows/dfb53cc6deb94bdda1fcca973091d3c2/triggers/When_an_HTTP_request_is_received/paths/invoke?api-version=2016-10-01&sp=%2Ftriggers%2FWhen_an_HTTP_request_is_received%2Frun&sv=1.0&sig=xA3RTIiTAA6UULqU5Ktop9OUrZcMbSd99liNbVhLmJA)"