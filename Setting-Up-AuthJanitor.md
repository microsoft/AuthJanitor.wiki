⚠️ _A better way of handling deployment and better setup instructions coming soon... for the moment use standard deployment practices for Azure Functions + Proxy to Azure Storage $web container_ ⚠️ 

# App Roles
The following App Roles must be defined in the AD application's manifest (feel free to change anything but the "value" field, as that's what's used by the application):
```
"appRoles": [
    {
        "allowedMemberTypes": [
            "User"
        ],
        "description": "Auditors have read-only access to everything",
        "displayName": "Auditor",
        "id": "eaa89ebc-645f-4303-a3d2-c99707ecef46",
        "isEnabled": true,
        "lang": null,
        "origin": "Application",
        "value": "auditor"
    },
    {
        "allowedMemberTypes": [
            "User"
        ],
        "description": "Global Administrators have read/write access to everything",
        "displayName": "Global Administrator",
        "id": "7618eef3-cc6f-4b88-9d3a-2b37800a0ce3",
        "isEnabled": true,
        "lang": null,
        "origin": "Application",
        "value": "globalAdmin"
    },
    {
        "allowedMemberTypes": [
            "User"
        ],
        "description": "Service Operators can approve and delete Rekeying Tasks",
        "displayName": "Service Operator",
        "id": "40252367-aab5-4c34-b34a-482f1939b4fc",
        "isEnabled": true,
        "lang": null,
        "origin": "Application",
        "value": "serviceOperator"
    },
    {
        "allowedMemberTypes": [
            "User"
        ],
        "description": "Secret Administrators can create and delete Managed Secrets",
        "displayName": "Secret Administrator",
        "id": "29c84dbb-a37a-4e05-bd56-33f57fc1e001",
        "isEnabled": true,
        "lang": null,
        "origin": "Application",
        "value": "secretAdmin"
    },
    {
        "allowedMemberTypes": [
            "User"
        ],
        "description": "Resource Administrators can create and delete Resources",
        "displayName": "Resource Administrator",
        "id": "bf424eef-2457-4d46-865c-a06fb1f53b2d",
        "isEnabled": true,
        "lang": null,
        "origin": "Application",
        "value": "resourceAdmin"
    }
]
```