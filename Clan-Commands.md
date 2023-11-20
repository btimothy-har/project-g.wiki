When using text commands, the global bot prefix is `$`. This may be overwritten at the server level. Check with a server moderator/administrator if you are unsure.

Optional parameters are indicated in _italics_.

***

### clan info
Gets information (and the Clan Link) about an in-game Clan.

More info: `$help clan info`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]clan info | clan_tag: A valid Clan Tag | $clan info #abcdef |
| Text | [p]findclan | clan_tag: A valid Clan Tag | $findclan #abcdef |
| Slash | /clan info | clan: A valid Clan Tag | /clan info #abcdef |
| Slash | /find-clan | clan: A valid Clan Tag | /find-clan #abcdef |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: All Bot Users.

***

### clan compo
View a Clan's Town Hall composition.

When viewing Guild Clans, shows the composition by registered members and in-game members.

More info: `$help clan compo`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]clan compo | clan_tag_or_abbreviation: A valid Clan Tag or registered Abbreviation. | $clan compo ao9 |
| Slash | /clan compo | clan: A valid Clan Tag. | /clan compo #abcdef |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: All Bot Users.

***

### clan strength
View a Clan's offensive strength by Townhall levels. Includes Hero levels, Troop completion percentage, and Spell completion percentage.

When viewing Guild Clans, only shows registered members.

More info: `$help clan strength`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]clan strength | clan_tag_or_abbreviation: A valid Clan Tag or registered Abbreviation. | $clan strength ao9 |
| Slash | /clan strength | clan: A valid Clan Tag. | /clan strength #abcdef |
| Application | Apps > Change Nickname| n/a | n/a |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: All Bot Users.

***

### clan members
View a Clan's membership roster. Displays Discord Links, Rank Status, and War Opt-In Status.

When viewing Guild Clans, shows registered members who are currently not in the in-game clan.

More info: `$help clan members`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]clan members | clan_tag_or_abbreviation: A valid Clan Tag or registered Abbreviation. | $clan members ao9 |
| Slash | /clan members | clan: A valid Clan Tag. | /clan members #abcdef |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: All Bot Users.

***

### clan games
Shows Clan Games stats for the selected clan.

More info: `$help clan games`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]clan games | clan_tag_or_abbreviation: A valid Clan Tag or registered Abbreviation. | $clan games ao9 |
| Slash | /clan games | clan: A valid Clan Tag.<br />season: The season to display stats for. | /clan games #abcdef 10-2023 |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: All Bot Users.

***

### clanset config
Set up bot options for a selected Clan. Bot options:
<ul>
<li> Recruiting Options: Custom Description, Recruiting TH Levels
<li> Discord Data Feeds
<li> Clan War Reminders
<li> Capital Raid Reminders
</ul>

More info: `$help clanset config`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]clanset config | clan_tag_or_abbreviation: A valid Clan Tag or registered Abbreviation. | $clanset config ao9 |
| Slash | /clan-set config | clan: A valid Clan Tag. | /clan-set config #abcdef |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Server Admins or Clan Leaders/Co-Leaders
<ul>
<li>If the Clan has an assigned Leader: Only Clan Leaders or Co-Leaders.
<li>If the Clan does not have an assigned Leader: Server Admins.
</ul>

***

### clanset leader
Change the Leader of a registered Clan. The Clan must be registered with an abbreviation.

More info: `$help clanset leader`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]clanset leader | clan_abbreviation: Registered clan abbreviation.<br />new_leader: The Discord User to be the new Leader. | $clanset leader ao9 @hello |
| Slash | /clan-set leader | clan: A registered Clan Tag.<br />new_leader: The Discord User to be the new Leader. | /clan-set leader #abcdef @hello |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Server Admins or Clan Leaders
<ul>
<li>If the Clan has an assigned Leader: Only the current Clan Leader.
<li>If the Clan does not have an assigned Leader: Server Admins.
</ul>

***

### clanset register
Registers an in-game Clan to the bot. Assigns an emoji, unicode emoji, and abbreviation.

The unicode emoji is a standard keyboard emoji that can be used when custom emojis cannot be used.

More info: `$help clanset register`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]clanset register | clan_tag: Tag of the Clan to register.<br />emoji: The Clan emoji.<br />unicode_emoji: The Clan unicode emoji.<br />abbreviation: The abbreviation for the Clan. | $clanset register #abcdef :emoji: :emoji: ABC |
| Slash | /clan-set register | clan: Tag of the Clan to register.<br />emoji: The Clan emoji.<br />unicode_emoji: The Clan unicode emoji.<br />abbreviation: The abbreviation for the Clan. | /clan-set register #abcdef :emoji: :emoji: ABC |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Server Admins

***

### clanset link
Links a Clan to this Discord Server. A link will consist of a Co-Leader Role, an Elder Role, and Member Role. Roles will be assigned to Discord Users when their accounts are registered or promoted/demoted while in the Clan.

More info: `$help clanset link`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]clanset link | clan_tag: Tag of the Clan to link.<br />coleader_role_id: Co-Leader Role ID<br />elder_role_id: Elder Role ID.<br />member_role_id: Member Role ID. | $clanset link #abcdef 123 123 134 |
| Slash | /clan-set link | clan: Tag of the Clan to link.<br />coleader_role: Co-Leader Role<br />elder_role: Elder Role<br />member_role: Member Role | /clan-set link #abcdef @role @role @role |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Server Admins

***

### clanset unlink
Unlinks a Clan from this Discord Server. Once unlinked, roles will no longer sync.

More info: `$help clanset unlink`

<b><u>Usage</u></b><br />
| --- | Command | Parameters | Example |
| --- | --- | --- | --- |
| Text | [p]clanset unlink | clan_tag: Tag of the Clan to unlink. | $clanset unlink #abcdef |
| Slash | /clan-set unlink | clan: Tag of the Clan to unlink. | /clan-set unlink #abcdef |

<b>Enabled in DMs?</b> No

<b>Permissions</b>: Server Admins

***