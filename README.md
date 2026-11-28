<h1 align="center">AD OU Structure Export / Import</h1>

<h3 align="center">Copy an Active Directory OU structure from one domain to another</h3>

<p align="center">
  <img src="https://img.shields.io/badge/PowerShell-5.1%20%7C%207%2B-5391FE?logo=powershell&logoColor=white" alt="PowerShell 5.1 | 7+">
  <img src="https://img.shields.io/badge/Active%20Directory-RSAT-0078D4" alt="Active Directory">
  <img src="https://img.shields.io/badge/format-CSV-2EA44F" alt="CSV">
</p>

Two PowerShell scripts that copy an OU and all its sub-OUs from one domain to another. Typically used to build a test environment that mirrors production.

| Script | Run in | What it does |
|---|---|---|
| `Export-OUStructure.ps1` | Source (e.g. production) | Exports an OU and all sub-OUs to a CSV file |
| `Import-OUStructure.ps1` | Target (e.g. test) | Creates the OU structure from the CSV file |

Only OUs are copied, not users, groups, computers or GPO links. The export only reads from AD.

---

## Requirements

| Component | Requirement |
|---|---|
| **PowerShell** | Windows PowerShell 5.1 or PowerShell 7+ |
| **Module** | `ActiveDirectory` (RSAT) |
| **Import** | Permission to create OUs in the target location |

---

## Quick start

**1. Export in the source domain**

```powershell
.\Export-OUStructure.ps1 -OUName Contoso -Path C:\temp\OU-Structure_Contoso.csv
```

**2. Copy the CSV file** to the target domain.

**3. Preview and import**

```powershell
.\Import-OUStructure.ps1 -Path C:\temp\OU-Structure_Contoso.csv -WhatIf
.\Import-OUStructure.ps1 -Path C:\temp\OU-Structure_Contoso.csv
```

> Start scripts with `.\`, since PowerShell does not run scripts from the current folder without a path.

Example output:

```text
Creating 208 OUs under: DC=test,DC=contoso,DC=local
  Already exists: OU=Contoso,DC=test,DC=contoso,DC=local
  Created:        OU=Sales,OU=Contoso,DC=test,DC=contoso,DC=local
Done. Created: 206  Already existed: 2  Errors: 0
```

---

## Reference

### Export-OUStructure.ps1

Each OU is saved with a path relative to the root OU's parent, so the structure can be created anywhere.

| Parameter | Description |
|---|---|
| `-OUName` | Name of the root OU. `-OUName` or `-SearchBase` is required |
| `-SearchBase` | Full DN of the root OU, if more than one OU has the same name |
| `-Path` | Output CSV file. Default `.\OU-Structure_<name>.csv` |

### Import-OUStructure.ps1

OUs are created parent before child. Existing OUs are skipped, so the import can be run again. Description and *Protect object from accidental deletion* are copied.

| Parameter | Description |
|---|---|
| `-Path` | CSV file from the export |
| `-TargetParentDN` | Where to create the structure. Default is the domain root |
| `-WhatIf` | Show what would be created without changing anything |

### CSV columns

<details>
<summary><b>Show columns</b></summary>

| Column | Example |
|---|---|
| `Name` | `Users` |
| `RelativeDN` | `OU=Users,OU=Sales,OU=Contoso` |
| `Depth` | `3` |
| `Description` | `Sales users` |
| `Protected` | `True` |
| `SourceDN` | `OU=Users,OU=Sales,OU=Contoso,DC=contoso,DC=local` |

The file is semicolon-delimited UTF-8 with BOM, so Excel shows characters like å, ä and ö correctly.
</details>

### Notes

- OU names with special characters are supported.
- Protected OUs cannot be deleted until protection is removed with `Set-ADOrganizationalUnit -ProtectedFromAccidentalDeletion $false`.
- Files from the earlier Swedish version (`OU-Struktur_*.csv`) can still be imported.
- The CSV describes your directory, so keep it out of the repository.

---

<p align="center">
  Made by <a href="https://www.linkedin.com/in/fardin-barashi-a56310a2/">Fardin Barashi</a> · <a href="LICENSE">License</a>
</p>
