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
![Export Solution - Settings](https://github.com/robertraaijmakers/vsts-extensions-dynamics365/blob/master/images/exportsolution/Settings.png)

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
![Activate SLA - Settings](https://github.com/robertraaijmakers/vsts-extensions-dynamics365/blob/master/images/activatesla/settings.png)

# Activate Duplicate Detection Rules
This task publishes the given duplicate detection rules. You can set options to specify which duplicate detection rules you want to activate. Sometimes it might be easier to execute this task multiple times if you have to manage a lot of duplicate detection rules.

## Settings
- Dynamics 365 Connection: The connection where the solution should be imported.
- Apply to all Duplicate Detection Rules: Whether it should publish all duplicate detection rules.
- Filter Base Entity: Selects (whether or not above is true) only the duplicate detection rules that have this entity name as base entity. You can also provide a list (e.g. "contact";"account").
- Exclude Duplicate Detection Rules: Visible only when 'apply to all' is true. A list of duplicate detection rules can be provided that should be excluded from publishing. When a filter is set in the base entity field you only have to provide duplicate detection rule names from rules with the given base entity.
- Include Duplicate Detection Rules: Visible only when 'apply to all' is false. A list of duplicate detection rules can be provided that should be published. Please note that when a filter of base entity is provided it will only activate duplicate detection rules with the provided name for the entered base entity.

## Preview
![Publish duplicate detection rules - Settings](https://github.com/robertraaijmakers/vsts-extensions-dynamics365/blob/master/images/setduplicatedetectionrulestatus/settings.png)