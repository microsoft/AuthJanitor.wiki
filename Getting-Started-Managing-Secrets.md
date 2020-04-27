To get started using AuthJanitor, follow the steps below to create your first Managed Secret. This assumes you have installed the AuthJanitor Automation -- the AdminApi and AdminUi packages, and that your username has been granted the appropriate appRoles.

# Verify Your Service is Supported
In the AuthJanitor Administrator UI, click the menu icon in the upper-right and select "Providers".

The Provider list is color coded by its purpose. Left borders colored blue are RekeyableObjectProviders. These are services which can have their keys rotated. Left borders colored gray are ApplicationLifecycleProviders. These are services which consume RekeyableObjectProviders. For example, a website (ApplicationLifecycleProvider) with a database (RekeyableObjectProvider).

# Add Resources to be Managed
In the AuthJanitor Administrator UI, click the menu icon in the upper-right and select "Resources".

From the Resource List page, click "Manage New Resource". A dialog will appear with the settings for the new Resource. Enter the name and description of this Resource (to help identify it later), and select the Provider to be used. These are grouped into Application Lifecycle Providers and Rekeyable Object Providers.

Once you have selected your Provider, the dialog will update with the Provider Configuration options. Some options have additional help and/or context if you hover over the question mark icon on the right side of the configuration option name. After filling out all the necessary options, click "Create".

# Group Resources Into a Managed Secret
In the AuthJanitor Administrator UI, click the menu icon in the upper-right and select "Managed Secrets".

From the Managed Secret List page, click "Create New Managed Secret". At the top of the dialog, there is a list of Resources with their names and descriptions. Select all of the Resources which participate in this Managed Secret, and enter a name and description. Enter a valid period in minutes (below, the program will compute and show the value in hours, days, months, etc. for convenience) which represents the amount of time between secret rotations.

The last option in the dialog is the "Approval Type(s)". There are five options available, the advantages and disadvantages of which are discussed at length in [Authentication & Authorization Concepts](./Authentication-Authorization-Concepts). Any number of these can be selected, but more secure options will be preferred over less secure if available. For example, if a Managed Secret can be rotated both by Administrator Sign-Off and Agent Identity, an Administrator will be notified of the expiry before the Agent Identity would automatically process it. This allows the Administrator to step in and execute the secret rotation with full traceability. If the Administrator does not perform this action or explicitly deny the task, the Agent Identity will execute the rotation when appropriate.

# Review and Approve Rekeying Tasks
When a Managed Secret nears its expiry time, a Rekeying Task is automatically created around that Managed Secret. If that Secret supports Administrator approval, a notification will be dispatched to those people. When the Administrator logs in to approve the Rekeying Task, they can (and should!) review the "Action Description" and "Risk" cards for each Resource involved in the Managed Secret. These pieces of information inform the Administrator as to what action(s) will be taken if they choose to approve that task.

**Congratulations, you have begun managing your application secrets with AuthJanitor!**