Mandatory parameters are indicated in **bold**.

### player
View Summary, Stats and Details for one or more Clash of Clans account(s).

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]player | player_tag: A Clash Player Tag | $player #abcdef |
| Slash | /player | member: A Discord User/Member<br />user_id: A Discord User ID<br />player: A Clash Player Tag | /player |
| Application | Apps > Clash Accounts | n/a | n/a |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: All Bot Users.

***

### profile
View a Discord Member's Clash of Clans Profile. Shows all linked Clash accounts. 
When running for yourself, this allows you to Add or Delete account links.

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]profile | discord_member: Mention a Discord User. | $profile @hello |
| Slash | /profile | member: A Discord User/Member | /profile hello |
| Application | Apps > User Profile | n/a | n/a |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: All Bot Users.

***

### nickname
Change your server nickname. Uses any of your linked Clash Accounts as your new nickname.

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]nickname | None | $nickname |
| Slash | /nickname | None | /nickname |
| Application | Apps > Change Nickname| n/a | n/a |

<b>Enabled in DMs?</b> No

<b>Permissions</b><br />
<ul>
<li> Text or Slash Commands: All Bot Users (for self)
<li> Application Command: All Bot Users (for self)
<li> Application Command: Must hold the rank of Clan Co-Leader (to use for others)
</ul>

***

### promote
Promote a Discord User in one or more of their Home Clan(s).

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]promote | discord_member: The Discord Member to promote. | $promote @hello |
| Slash | /promote | discord_member: The Discord Member to promote. | /promote @hello |

<b>Enabled in DMs?</b> No

<b>Permissions</b><br />
Must hold the rank of Clan Co-Leader in any Guild Clan. Clan-specific permissions apply:
<ul>
<li> You can only promote for Clans that you are a Leader/Co-Leader in.
<li> Only Clan Leaders and Co-Leaders can promote Elders/Members.
<li> Leaders and Co-Leaders cannot be promoted.
<li> A User must have active accounts in that Clan to be eligible for promotion.

