# PfxImport

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Thumbprint** | Key | String | The thumbprint (unique identifier) of the PFX file you're importing. | |
| **Path** | Write | String | The path to the PFX file you want to import. | |
| **Location** | Key | String | The Windows Certificate Store Location to import the PFX file to. | LocalMachine, CurrentUser |
| **Store** | Key | String | The Windows Certificate Store Name to import the PFX file to. | |
| **Exportable** | Write | Boolean | Determines whether the private key is exportable from the machine after it has been imported | |
| **Credential** | Write | PSCredential | A `PSCredential` object that is used to decrypt the PFX file. | |
| **Ensure** | Write | String | Specifies whether the PFX file should be present or absent. | Present, Absent |
| **FriendlyName** | Write | String | The friendly name of the certificate to set in the Windows Certificate Store. | |

## Description

The resource is used to import a PFX certificate into a Windows certificate
store.

## Requirements

- Target machine must be running Windows Server 2008 R2 or later.
- To import a certificate exported using `AES256_SHA256` cryptographic
  algorithm, the target machine must be running build 1709 or later of
  Windows 10 or Windows Server 2016.

  If importing a PFX certificate exported with `AES256_SHA256` cryptographic
  algorithm on a target machine running a Windows 10 or Windows Server 2016
  build earlier than 1709, the following error will occur:

  `The PFX file you are trying to import requires either a different password
  or membership in an Active Directory principal to which it is protected.`

## Examples

### Example 1

Import a PFX into the 'WebHosting' Local Machine certificate store and
bind it to an IIS Web Site.

```powershell
Configuration PfxImport_InstallPFXForWebSite_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullorEmpty()]
        [System.Management.Automation.PSCredential]
        $Credential
    )

    Import-DscResource -ModuleName CertificateDsc
    Import-DscResource -ModuleName xWebAdministration -ModuleVersion 3.1.1

    Node localhost
    {
        WindowsFeature IIS
        {
            Ensure = 'Present'
            Name   = 'Web-Server'
        }

        PfxImport CompanyCert
        {
            Thumbprint = 'c81b94933420221a7ac004a90242d8b1d3e5070d'
            Path       = '\\Server\Share\Certificates\CompanyCert.pfx'
            Location   = 'LocalMachine'
            Store      = 'WebHosting'
            Credential = $Credential
            DependsOn  = '[WindowsFeature]IIS'
        }

        xWebsite CompanySite
        {
            Ensure          = 'Present'
            Name            = 'CompanySite'
            State           = 'Started'
            PhysicalPath    = "B:\Web\CompanySite"
            ApplicationPool = "CompanyPool"
            BindingInfo     =
                    MSFT_xWebBindingInformation {
                        Protocol = 'HTTPS'
                        Port = 443
                        CertificateThumbprint = 'c81b94933420221a7ac004a90242d8b1d3e5070d'
                        CertificateStoreName = 'WebHosting'
                        HostName = "www.example.com"
                    }
            DependsOn       = '[WindowsFeature]IIS','[PfxImport]CompanyCert'
        }
    }
}
```

### Example 2

Import a PFX into the 'My' Local Machine certificate store.

```powershell
Configuration PfxImport_InstallPFX_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullorEmpty()]
        [System.Management.Automation.PSCredential]
        $Credential
    )

    Import-DscResource -ModuleName CertificateDsc

    Node localhost
    {
        PfxImport CompanyCert
        {
            Thumbprint = 'c81b94933420221a7ac004a90242d8b1d3e5070d'
            Path       = '\\Server\Share\Certificates\CompanyCert.pfx'
            Location   = 'LocalMachine'
            Store      = 'My'
            Credential = $Credential
        }
    }
}
```

### Example 3

Remove a PFX certificate from the 'My' Local Machine certificate store.

```powershell
Configuration PfxImport_RemovePFX_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullorEmpty()]
        [System.Management.Automation.PSCredential]
        $Credential
    )

    Import-DscResource -ModuleName CertificateDsc

    Node localhost
    {
        PfxImport CompanyCert
        {
            Thumbprint = 'c81b94933420221a7ac004a90242d8b1d3e5070d'
            Location   = 'LocalMachine'
            Store      = 'My'
            Credential = $Credential
            Ensure     = 'Absent'
        }
    }
}
```

### Example 4

Import a PFX into the 'My' Local Machine certificate store and
set the Fiendly Name to 'Web Site Certificate'.

```powershell
Configuration PfxImport_FriendlyName_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullorEmpty()]
        [System.Management.Automation.PSCredential]
        $Credential
    )

    Import-DscResource -ModuleName CertificateDsc

    Node localhost
    {
        PfxImport CompanyCert
        {
            Thumbprint   = 'c81b94933420221a7ac004a90242d8b1d3e5070d'
            Path         = '\\Server\Share\Certificates\CompanyCert.pfx'
            Location     = 'LocalMachine'
            Store        = 'My'
            Credential   = $Credential
            FriendlyName = 'Web Site Certificate'
        }
    }
}
```

