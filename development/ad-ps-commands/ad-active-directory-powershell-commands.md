# ( AD ) Active Directory Powershell Commands

## Get all users by last login

```powershell
Get-ADUser -filter {enabled -eq $true} -Properties * | Select-Object Name, @{N='LastLogon'; E={[DateTime]::FromFileTime($_.LastLogon)}}|Sort-Object LastLogon -Descending
```

```powershell
Get-ADUser -filter * -Properties "LastLogonDate" | select name, LastLogonDate
```

## Get all users password expiration times

```powershell
Get-ADUser -filter {Enabled -eq $True -and PasswordNeverExpires -eq $False} -Properties "DisplayName", "msDS-UserPasswordExpiryTimeComputed"  |Select-Object -Property "Displayname",@{Name="ExpiryDate";Expression={[datetime]::FromFileTime($_."msDS-UserPasswordExpiryTimeComputed")}}
```

## Get one user by email

```powershell
Get-ADUser -Identity "<username>" -Properties "LastLogonDate"
```

Better way to get all users and sort to make a file after properties add what you want to display also put after select object

```powershell
Get-ADUser -filter {enabled -eq $true} -Properties emailaddress,lastlogondate | Select-Object 	Name,emailaddress,lastlogondate 
```

## Finding accounts that is locked, or disabled

Users on the domain is locked out

```powershell
Search-ADAccount -Locked |Select Name, LockedOut, LastLogonDate
```

Users that has expired account

```powershell
Search-ADAccount -AccountExpired
```

Users that has disabled account

```powershell
Search-ADAccount -AccountDisabled
```

Users that has inactive account

```powershell
Search-ADAccount -AccountInactive
```

All inactive accounts

```powershell
Search-ADAccount -AccountInactive | Where-Object {$_.Enabled -match 'False'} | select Name, LastLogonDate,Enabled 
```

or

```powershell
$InactiveUsers = Get-ADUser -Filter {LastLogonDate -lt ((Get-Date).AddDays(-90))} -SearchBase "DC=$DomainName" -Property Name, LastLogonDate
Write-Host "The following user accounts have been inactive for more than 90 days:"
Foreach ($InactiveUser in $InactiveUsers)
{
    Write-Host $InactiveUser.Name
}
```

## Users

Get when user is created

```powershell
Get-ADUser Toms -Properties whenCreated | Select Name,whenCreated
```

Get user count in hole of Domain

```powershell
(Get-ADUser -filter *).count
```

Get device count

```powershell
(Get-ADComputer -filter *).count
```

Get count disabled users Count

```powershell
(Get-ADUser -LDAPFilter '(userAccountControl:1.2.840.113556.1.4.803:=2)').count
```

Get count disabled user where not in a group

```powershell
(Get-ADUser -Filter 'Enabled -eq $false' -Properties DistinguishedName | Where-Object { $_.DistinguishedName -notlike "*OU=change_me*" }).Count
```

Get count enabled users&#x20;

```powershell
a. (Get-ADUser -LDAPFilter '(!userAccountControl:1.2.840.113556.1.4.803:=2)').count
```

```powershell
b. (Get-ADUser -filter "enabled -eq 'true'").count
```

Users that password that never expires count

```powershell
(Search-ADAccount -PasswordNeverExpires | FT Name,ObjectCkass -A).count
```

What Users that password that never expires count

```powershell
(Search-ADAccount -PasswordNeverExpires | FT Name,ObjectCkass -A)
```

Get user last time he changed his password

```powershell
get-aduser -properties pwdlastset | select @{Name="PasswordLastSet";Expression={\[datetime\]::FromFileTimeUTC($_.pwdlastset)}}
```

Find when user changed their password last

```powershell
get-aduser <username> -properties pwdlastset | select @{Name="PasswordLastSet";Expression={\[datetime\]::FromFileTimeUTC($_.pwdlastset)}}
```

```powershell
get-aduser -identity <username> -properties passwordlastset | ft Name, passwordlastset
```

Users after a month of not logging in

```powershell
(Get-ADUser -Filter * -Properties OperatingSystem, LastLogonDate | Where { $_.LastLogonDate -LT (Get-Date).AddDays(-30) }).count
```

Users who clocked in within a month

```powershell
(Get-ADUser -Filter * -Properties OperatingSystem, LastLogonDate | Where { $_.LastLogonDate -GT (Get-Date).AddDays(-30) }).count
```

Get when user accounts was created

```powershell
$When = ((Get-Date).AddDays(-30)).Date
Get-ADUser -Filter {whenCreated -ge $When} -Properties whenCreated
```

### Groups

Finding users who have not changed their password recently&#x20;

```powershell
Get-ADGroup -filter * | Get-ADGroupMember -Recursive | Get-ADUser -Properties * | select Name, MemberOf
```

Get all groups

```powershell
Get-ADGroup -Filter *
```

```powershell
(Get-ADGroup -Filter * ).count
```

```powershell
Get-ADGroup -filter * | select Name
```

Get groups that has no users

```powershell
Get-ADGroup -Filter * -Properties Members | where {-not $_.members} | select Name
```

Find counts of members in all groups

```powershell
Get-ADGroup -Filter * -Properties Member | Select Name,@{n="MemberCount";e={$_.Member.Count}}
```

```powershell
Get-ADGroup -Filter * -Properties Member | Select Name,@{n="MemberCount";e={$_.Member.Count}} | Sort-Object MemberCount
```

Get when AD groups was created

```powershell
$When = ((Get-Date).AddDays(-30)).Date
Get-ADGroup -Filter {whenChanged -ge $When} -Properties whenChanged
```

Get filtered group name

```powershell
Get-ADGroup -Filter {Name -like '*legal*'} | Select-Object Name
```

Count users in a certain group

```powershell
(Get-ADUser -SearchBase "OU=Disabled,OU=Users,DC=domain,DC=local" -Filter 'Enabled -eq $false').Count
```

### Group members

Basic

```powershell
Get-AdGroupMember
```

Get group members by group name and select properties

```powershell
Get-ADGroupMember -Identity Administrators | Select-Object name, objectClass,distinguishedName
```

Get group members by group  scope

```powershell
Get-ADGroup -Filter {GroupScope -eq "DomainLocal"} | Get-ADGroupMember | Select-Object name, objectClass,distinguishedName
```

Get all group members

```powershell
Get-ADGroupMember -Identity "2022 Legal Hold" | Select-Object Name, SamAccountName
```

```powershell
Get-ADGroupMember -Identity 'Enterprise Admins' -Recursive
```

Get group members output grid

```powershell

Get-ADGroupMember -Identity Administrators | Select-Object name, objectClass,distinguishedName | Out-GridView
```

## Devices&#x20;

Get count of what operating system is on the network

```powershell
Get-ADComputer -Filter "name -like '*'" -Properties operatingSystem | group -Property operatingSystem | Select Name,Count
```

Get device names for operating system

```powershell
Get-ADComputer -Filter 'operatingsystem -like "*server*" -and enabled -eq "true"' `
-Properties Name,Operatingsystem,OperatingSystemVersion,IPv4Address |
Sort-Object -Property Operatingsystem |
Select-Object -Property Name,Operatingsystem,OperatingSystemVersion,IPv4Address
```

Get count for computers in searched filter

```powershell
(Get-ADComputer -Filter 'operatingsystem -like "*7*" -and enabled -eq "true"' 
 -Properties Name,Operatingsystem,OperatingSystemVersion,IPv4Address |
 Sort-Object -Property Operatingsystem |
 Select-Object -Property Name,Operatingsystem,OperatingSystemVersion,IPv4Address).count
```

Get count of exact name of computers no wild cards

```powershell
(Get-ADComputer -Filter "OperatingSystem -eq 'Windows 10 Pro'" | ft).count
```

#### File&#x20;

Create a file at A location

```powershell
New-Item -Path "file.txt" -ItemType File
```
