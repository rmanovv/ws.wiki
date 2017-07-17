Allow non-administrators Remote Desktop (RDP) Access to Domain Controller

Allow non-administrators RDP Access to Domain Controller
By default, only the members of Domain Admins group have the remote RDP access to the domain controllers. In this article we’ll show how to grant domain users  RDP access to the domain controllers.

Many can quite reasonably object why ordinary domain users should have access to the DC desktop. Indeed, in small or middle size infrastructures, when several administrators with the privileges of domain admins maintain them, you’ll hardly need this. However, in large corporate networks maintained by many administrators, it may become necessary to grant RDP access to the DC for different server administration groups, monitoring team, duty administrators, or other technical specialists. Also, sometimes some third-party services, not managed by the domain administrators, are deployed on the DC, and there’s a need to maintain these services.

The matter is that the possibility of the RDP connection in Windows is determined by Allow log on through Remote Desktop Services policy (In Windows 2003 or earlier this policy is called Allow log on through terminal services). After the server is promoted to the DC, only the Administrators group is left in this policy.

To allow connection to the domain controllers members of the Remote Desktop Users group you need to:

Start local policy editor (gpedit.msc)
Go to Computer Configuration -> Windows settings -> Security Settings -> Local policies -> User Rights Assignment
Find the policy Allow log on through Remote Desktop Services
Edit the policy by adding the local group Remote Desktop Users (like this: dc-name\Remote Desktop Users), a domain user, or a group (like this: domain\somegroupname) to it
Run the update of the local policies