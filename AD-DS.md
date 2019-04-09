# SSO Resources
WinINet will not automatically send Negotiate credentials to machines that are not marked in the 'Local Intranet' zone. A key learning for me was to also set the 'Wow6432Node' because some worker processes are 32-bit.

* [Intranet site is identified as an Internet site when you use an FQDN or an IP address](https://support.microsoft.com/en-us/help/303650/intranet-site-is-identified-as-an-internet-site-when-you-use-an-fqdn-o)
* [Internet Explorer security zones registry entries for advanced users](https://support.microsoft.com/en-us/help/182569/internet-explorer-security-zones-registry-entries-for-advanced-users)
* Related: [SSO to AAD by sending Kerberos credential to the cloud](https://docs.microsoft.com/en-us/azure/active-directory/hybrid/how-to-connect-sso-quick-start#step-3-roll-out-the-feature)

# Group Policy
* [Manage Local Group Policy Objects from PowerShell and Desired State Configuration](https://davewyatt.wordpress.com/2015/03/31/manage-local-group-policy-objects-from-powershell-and-desired-state-configuration/)

# Impersonation Resources
* [Resource Based Delegation in Server 2012](https://blogs.uw.edu/kool/2016/10/26/kerberos-delegation-in-active-directory/)
* [Impersonation Level Information](https://docs.microsoft.com/en-us/dotnet/framework/wcf/feature-details/delegation-and-impersonation-with-wcf)
* [Privileges in Windows](https://docs.microsoft.com/en-us/windows/desktop/secauthz/privileges)
* [Library for Managing Privileges in .NET](https://archive.codeplex.com/?p=processprivileges)
* [Configure Delegation in PowerShell](https://4sysops.com/archives/how-to-configure-computer-delegation-with-powershell/)
* [Kerberos in IIS](https://blogs.msdn.microsoft.com/chiranth/2014/04/17/setting-up-kerberos-authentication-for-a-website-in-iis/) 
* [ASP.NET Impersonation](https://support.microsoft.com/en-us/help/306158/how-to-implement-impersonation-in-an-asp-net-application)
* [ASP.NET Impersonation and IIS](https://blogs.msdn.microsoft.com/autz_auth_stuff/2011/05/06/impersonation/)
* [IIS Errors](https://blogs.iis.net/rickbarber/working-past-500-internal-server-error)
* [Kerberos Extension Spec](https://msdn.microsoft.com/en-us/library/cc246080.aspx)
* [How Windows Server 2012 Eases the Pain of Kerberos Constrained Delegation, Part 1](https://www.itprotoday.com/windows-server/how-windows-server-2012-eases-pain-kerberos-constrained-delegation-part-1)
* [How Windows Server 2012 Eases the Pain of Kerberos Constrained Delegation, Part 2](https://www.itprotoday.com/windows-server/how-windows-server-2012-eases-pain-kerberos-constrained-delegation-part-2)
* [Kerberizing Applications Using Security Support Provider Interface](http://www.informit.com/articles/article.aspx?p=20989)
* [S4U2Self with GSSAPI](https://web.mit.edu/kerberos/krb5-latest/doc/appdev/gssapi.html)

# Services
* [Setup AD Certificate Services](https://www.virtuallyboring.com/setup-microsoft-active-directory-certificate-services-ad-cs/)