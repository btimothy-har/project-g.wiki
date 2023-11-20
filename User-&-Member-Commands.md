When using text commands, the global bot prefix is `$`. This may be overwritten at the server level. Check with a server moderator/administrator if you are unsure.

Optional parameters are indicated in _italics_.

***

### player
View Summary, Stats and Details for one or more Clash of Clans account(s).

More info: `$help player`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]player | <i>player_tag</i>: A Clash Player Tag | $player #abcdef |
| Slash | /player | <i>member</i>: A Discord User/Member<br /><i>user_id</i>: A Discord User ID<br /><i>player</i>: A Clash Player Tag | /player |
| Application | Apps > Clash Accounts | n/a | n/a |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: All Bot Users.

***

### profile
View a Discord Member's Clash of Clans Profile. Shows all linked Clash accounts. 
When running for yourself, this allows you to Add or Delete account links.

More info: `$help profile`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]profile | <i>discord_member</i>: Mention a Discord User. | $profile @hello |
| Slash | /profile | <i>member</i>: A Discord User/Member | /profile hello |
| Application | Apps > User Profile | n/a | n/a |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: All Bot Users.

***

### nickname
Change your server nickname. Uses any of your linked Clash Accounts as your new nickname.

More info: `$help nickname`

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

More info: `$help promote`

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
</ul>

***

### demote
Demote a Discord User in one or more of their Home Clan(s).

More info: `$help demote`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]demote | discord_member: The Discord Member to demote. | $demote @hello |
| Slash | /demote | discord_member: The Discord Member to demote. | /demote @hello |

<b>Enabled in DMs?</b> No

<b>Permissions</b><br />
Must hold the rank of Clan Co-Leader in any Guild Clan. Clan-specific permissions apply:
<ul>
<li> You can only demote for Clans that you are a Leader/Co-Leader in.
<li> Only Clan Leaders can demote Co-Leaders.
<li> Leaders and Members cannot be demoted.
<li> A User must have active accounts in that Clan to be eligible for demotion.
</ul>

***

### member add
Registers a member to a Guild Clan. This is a permanent registration, regardless of the member's in-game clan.

Prompts you to select accounts to add from a list of already-linked accounts. Optionally provides the option to add accounts by tag as well.

More info: `$help member add`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]member add | discord_member: The Discord Member to add. | $member add @hello |
| Slash | /member add | discord_member: The Discord Member to add. | /member add @hello |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Must hold the rank of Clan Co-Leader in any Guild Clan. 

***

### member remove
Removes a member from a Guild Clan. This deletes the permanent registration set through `member add`.

More info: `$help member remove`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]member remove | discord_member: The Discord Member to remove. | $member remove @hello |
| Slash | /member remove | discord_member: The Discord Member to remove.<br />discord_id: The Discord Member (by ID) to remove.<br />player: The Account Tag to remove. | /member remove |

*When using the Slash variant, at least one parameter must be provided.

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Must hold the rank of Clan Co-Leader in any Guild Clan. 