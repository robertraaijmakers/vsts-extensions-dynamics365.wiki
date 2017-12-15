# Introduction
We assume that you have gained access to the Dynamics 365 extension in Visual Studio Team Services and that you have installed the latest version. If not, please make sure you do according to the VSTS manual. https://<<yourvisualstudio>>.visualstudio.com/_admin/_extensions?tab=manage&status=active

# Export Dynamics 365 Solutions
The export solution task will always export an unmanaged and managed version of the solution.
The files will be temporarily stored to the path you specify. Afther the step is finished you need to copy the files from this directory to your build artifacts. This can be done with "Publish Artifact" step.

## Settings
- Export Location: The location where the files are temporarily stored.
- Dynamics 365 Connection: The Dynamics 365 connection (managed via services and vsts).
- Solution Name: The unique name of the solution (not the display name!)
- Use Build Number: If the build number of this build should be used to version the solution file (in de environment specified). This will update the version number of the solution and after that exports the solution.
- Export Settings Options: All the settings that you can export and include in the solution.

## Preview
![Import Solution - Settings](https://github.com/robertraaijmakers/vsts-extensions-dynamics365/blob/master/images/exportsolution/settings.png)

# Import Dynamics 365 Solutions
This task will import a solution file into a Dynamics 365 environment. You can stage a solution for upgrade (if it's a managed solution) and even immediately apply the solution upgrade.

## Settings
- Solution File: The location where your (un)managed solution is stored (preferably your build artifact)
- Dynamics 365 Connection: The connection where the solution should be imported.
- Overwrite Customizations: Will overwrite existing customizations (see documentation Microsoft)
- Skip Product Update Dependencies: Will skip dependencies introduced by new product upgrades (see documentation Microsoft)
- Convert to managed: Converts unmanaged attributes (not included in a solution) into your managed solution (see documentation Microsoft)
- Stage for upgrade: Stages the solution for upgrade
- Apply upgrade: Applies the upgrade after import is complete.
- Store import log: If true, give the location and the import log will be saved there. Please note that you need to upload it to another location if you want to keep it for later and view the details.

## Preview
![Import Solution - Settings](https://github.com/robertraaijmakers/vsts-extensions-dynamics365/blob/master/images/importsolution/settings.png)

# Activate SLA's
This task activates the SLA's. You can set options if it should enable all SLA's (with the exception of some, given by name). Or to import no SLA's except the ones specified by name.

Please note that the lists should be specified as follows: "your sla name";"another sla name";"some other sla name". With 'quotes' and ';'. This doesn't apply to the "Default SLA Name" field, since the default SLA can only be one.

## Preview
![Import Solution - Settings](https://github.com/robertraaijmakers/vsts-extensions-dynamics365/blob/master/images/activatesla/settings.png)