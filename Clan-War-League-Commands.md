When using text commands, the global bot prefix is `$`. This may be overwritten at the server level. Check with a server moderator/administrator if you are unsure.

Optional parameters are indicated in _italics_.

***

### mycwl
Manage your CWL Signup, view your CWL Rosters, or your Stats.

This menu automatically changes depending on the current state of CWL.

More info: `$help mycwl`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]mycwl | None | $mycwl |
| Slash | /mycwl | None | /mycwl |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Must have an account registered as a Member in a Guild clan.

***

### cwl info
Displays information and details on how CWL is run.

More info: `$help cwl info`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]cwl info | None | $cwl info |
| Slash | /cwl info | None | /cwl info |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: All Bot Users.

***

### cwl setup
Set up panel for the current CWL Season. Also provides an overview of current signups by League Groups.

Seasons automatically advance after the 15th of each month.

More info: `$help cwl setup`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]cwl setup | None | $cwl setup |
| Slash | /cwl setup | None | /cwl setup |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Server Admin.

***

### cwl clan group
View a Clan's current CWL Group. Only usable for registered CWL Clans, when CWL has started in that Clan.

More info: `$help cwl clan group`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]cwl clan group | clan_tag: A valid CWL Clan. | $cwl clan group #abcdef |
| Slash | /cwl clan group | clan: A valid CWL Clan. | /cwl clan group #abcdef |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Must have an account registered as a Member in a Guild clan.

***

### cwl clan roster
View a Clan's current CWL Roster. Only usable for registered CWL Clans. The Roster must be finalized for the Roster to be shown.

More info: `$help cwl clan roster`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]cwl clan roster | clan_tag: A valid CWL Clan. | $cwl clan roster #abcdef |
| Slash | /cwl clan roster | clan: A valid CWL Clan. | /cwl clan roster #abcdef |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Must have an account registered as a Member in a Guild clan.

***

### cwl clan list
List all Clans available for CWL.

More info: `$help cwl clan list`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]cwl clan list | None | $cwl clan list|
| Slash | /cwl clan list | None | /cwl clan list |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Server Admin.

***

### cwl clan add
Register a Clan to the Bot as an available CWL Clan. Clans do not need to be registered or be a Guild Clan. CWL Links are handled separately.

This does not enable the Clan for the current CWL Season. To do so, use the `cwl setup` command.

More info: `$help cwl clan add`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]cwl clan add | clan_tag: The Tag of the Clan to add.<br />cwl_channel: Mention the Discord Channel for the Clan's CWL.<br />cwl_role: The Role to assign to CWL Participants. | $cwl clan add #abcdef #channel @role |
| Slash | /cwl clan add | clan: The Tag of the Clan to add.<br />channel: Mention the Discord Channel for the Clan's CWL.<br />role: The Role to assign to CWL Participants. | /cwl clan add #abcdef #channel @role |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Server Admin.

***

### cwl clan remove
Removes a Clan from the CWL Master List.

If the Clan is currently enabled for Clan War League, this will remove it from the current season.

More info: `$help cwl clan remove`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]cwl clan remove | clan_tag: The Tag of the Clan to remove. | $cwl clan remove #abcdef |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Bot Owner.

***

### cwl roster setup
Opens the interactive roster setup menu for a CWL Clan. The Clan must be enabled for the current CWL Season.

For information about CWL Rosters: `$help cwl roster`

More info: `$help cwl roster setup`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]cwl roster setup | clan_tag: The Tag of the Clan to set up. | $cwl roster setup #abcdef |
| Slash | /cwl roster setup | clan: The Tag of the Clan to set up. | /cwl roster setup #abcdef |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Server Admin.

***

### cwl roster export
Export the current CWL Roster to Excel. Only exports the currently open CWL Season.

For information about CWL Rosters: `$help cwl roster`

More info: `$help cwl roster export`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]cwl roster export | None | $cwl roster export |
| Slash | /cwl roster export | None | /cwl roster export |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Is Co-Leader in a Guild Clan.

***

### cwl roster add
Administratively add a Player to a Clan's Roster. This works even after the Roster has been finalized and locked.

For information about CWL Rosters: `$help cwl roster`

More info: `$help cwl roster add`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]cwl roster add | clan_tag: Tag of the Clan to add to.<br />player_tag: Tag of the Player to Add. | $cwl roster add #abcdef #zyxuvt |
| Slash | /cwl roster add | clan: Tag of the Clan to add to.<br />player: Tag of the Player to Add. | /cwl roster add #abcdef #zyxuvt |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Server Admin.

***

### cwl roster remove
Administratively remove a Player from a Clan's Roster. This also cancels a user's registration. This works even after the Roster has been finalized and locked.

For information about CWL Rosters: `$help cwl roster`

More info: `$help cwl roster remove`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]cwl roster remove | player_tag: Tag of the Player to remove. | $cwl roster remove #zyxuvt |
| Slash | /cwl roster remove | player: Tag of the Player to remove. | /cwl roster remove #zyxuvt |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Server Admin.

***