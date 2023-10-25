<p align="center">
<img width="300" height="300" src="https://i.imgur.com/Jvl69VC.jpg">
</p>

<h1>About N.E.B.U.L.A.</h1>
<p align="center">
<i><b>N</b>anotech <b>E</b>nhanced <b>B</b>ot <b>U</b>nit & <b>L</b>eader's <b>A</b>ssistant</i>
</p>

Codenamed _Project G_, N.E.B.U.L.A. is the official name of the custom Discord Bot used by The Assassins Guild and the AriX Alliance, both Clash of Clans Communities. N.E.B.U.L.A. provides extensive capabilities for Clan Leaders to manage their Clans, in addition to custom features available to Community Members.

As a private bot, N.E.B.U.L.A. is not available for public use. The Project G repo contains the code components unique to N.E.B.U.L.A., and is available under the [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.en.html) license.

N.E.B.U.L.A. provides:
<ul>
<li>Clash of Clans API Connectivity using <a href="https://github.com/mathsman5133/coc.py">coc.py</a></li>
<li>Data Tracking (and Storage) for Players and Clans</li>
<li>User Commands in Discord</li>
</ul>

<h1>Commands</h1>
Majority of commands are available in both text-based format and as application commands ("slash commands"). Slash commands provide more depth and ease of use compared to text commands.
<br /><br />
The sub-sections of this Wiki provide detailed documentation for specific Commands.
<br /><br />
The default prefix for text commands is <u>$</u>.

<h1>Clan Management</h1>
Clans refer to unique in-game Clans, identified by their in-game Clan Tag.
<br /><br />
N.E.B.U.L.A. distinguishes Clans in several categories. Categories are not mutually exclusive, and a Clan typically will belong to more than one (e.g. a Guild Clan is also a Registered Clan, and is typically used as a War League Clan as well).
<br /><br />
The below category terminologies will be used throughout this Wiki.
<br /><br />
 
| Category | Description | Enabled Fields & Features |
| --- | --- | --- |
| Guild Clan | A Clan that has been conferred Guild status, being a full-member Clan of The Assassins Guild. | <ul><li>Single identified leader.</li><li>Promote/demote users in the Clan.</li><li>Custom Clan Description & Recruiting options.</li><li>Will show up in embedded Information & Application messages.</li></ul> |
| Registered Clan | A Clan that has been registered with unique identifiers. | <ul><li>Custom abbreviation to identify the Clan.</li><li>Clan Link can be retrieved with `$abbreviation`.</li><li>Custom Emoji to identify the Clan.</li><li>Will show up in embedded Information & Application messages.</li></ul> |
| War League Clan | A Clan that has been enabled for Clan War Leagues. | <ul><li>Available for selection and rostering in the CWL module.</li></ul> |
| Regular Clan | All other Clans. | n/a |

<h3>Clan Ranks</h3>
N.E.B.U.L.A. will not recognize in-game ranks. Instead, N.E.B.U.L.A. has its own ranking system that applies rank roles by Discord User, regardless of the in-game status of that member. N.E.B.U.L.A.'s ranking system uses the same in-game ranks:
<ul>
<li>Leader</li>
<li>Co-Leader</li>
<li>Elder</li>
<li>Member</li>
</ul>

For a rank to be legitimate, the Discord User must have at least <u>one</u> Clash Account that holds Clan Member status (see below on Member Management).

<h3>Clan Links</h3>
Clans can be linked to multiple Discord Servers. When linked, a Clan will have associated Discord Roles: Co-Leader, Elder, Member. Members with the respective Ranks will be assigned the associated roles. 

<h3>Clan Events</h3>
This section covers the tracking of in-game Clan Events: Clan Wars (classic & friendly), Clan War Leagues and Capital Raid Weekends. If events are not tracked, Stat/Performance Tracking and Event Reminders will not work.
<br /><br />

| Category | Clan Wars | Raid Weekends |
| --- | --- | --- |
| Guild Clan | Yes | Yes |
| Registered Clan | Yes | Yes |
| War League Clan | Yes | No |
| Regular Clan | No | No |

**For Clan Wars and Clan War Leagues to be tracked, the Clan's War Log <u>MUST</u> be set to public.** To make use of these features, ensure that the Clan's War Log is set to public:<br /><br />
<img width="500" src="https://i.imgur.com/yQQmLmm.jpg">

<h1>Player Management</h1>
Players refer to unique Clash Accounts, identified by their in-game Player Tag. Like Clans, Players are distinguished by category, and the below category terminologies will be used throughout this Wiki.
<br /><br />

| Category | Description | Enabled Fields & Features |
| --- | --- | --- |
| Clan Member | A Player registered to a Guild Clan as a full member. | <ul><li>Shows up in Clan Membership reports.</li><li>Able to be promoted/demoted.</li><li>Receives perks for Guild activity.</li><li>Receives linked Clan roles.</li></ul> |
| Registered Player | A Player registered to a Discord User recognized by N.E.B.U.L.A.. | <ul><li>Shows up in user-related activity/commands.</li><li>May receive limited number of perks for Guild activity.</li></ul> |
| Visiting Player | A non-Member Player currently in a Guild Clan. | <ul><li>Shows up in some membership reports.</li><li>May receive limited number of perks for Guild activity.</li></ul> |
| Regular Player | All other Players. | n/a |

<h1>Member Management</h1>
Members refer to <i>persons</i>, rather than player accounts. A Member is typically represented by a Discord Account (by ID). Multiple Players can be linked to one Member, but a Member cannot be linked to more than one Player.
<br /><br />
Like Players and Clans, Members belong to various categories:
<br /><br />

| Category | Description | Enabled Fields & Features |
| --- | --- | --- |
| Clan Member | This Member has at least one Account with Clan Member status. | <ul><li>Receives Clan Member benefits.</li><li>Clan Roles will be synced.</li></ul> |
| Guild Member | This Member is known by N.E.B.U.L.A.<br />(i.e. is in the servers that N.E.B.U.L.A. is in). | <ul><li>Able to use N.E.B.U.L.A. Commands.</li></ul> |
| Unknown Member | A Member not known by N.E.B.U.L.A.. | n/a |

<h1>Clan War Leagues (CWL)</h1>
The Assassins Guild runs its own CWL system on an opt-in basis. Guild Clans can choose to participate in the Guild's CWL system, or run their own CWL. 
<br /><br />
When participating in CWL:
<ul>
<li>Members indicate a preferred League level that they wish to participate in.
<li>Members who sign up for CWL are rostered into Clans within their preferred League level.
<li>During the CWL week, members will have to move to their assigned CWL clans to participate in CWL.
</ul>

This system provides Players with a CWL experience best aligned with their skill level.

<h1>E.C.L.I.P.S.E.</h1>
Otherwise known as an Extraordinarily Cool Looking, Interactive & Professional Search Engine, ECLIPSE is envisioned as a knowledge-base for everything Clash of Clans. 
<br /><br />
At this juncture, ECLIPSE only houses a War Base Vault. The War Base Vault is accessible to Clan Members.

<h1>The Guild Bank</h1>
Broadly speaking, the Guild Bank refers to the currency system and its associated rewards run by the Guild. Specifically for N.E.B.U.L.A., this refers to the set of bot features needed to run the Bank.

<h3>Bank Accounts</h3>
All Account Balances are global (i.e. they are shared across all Servers). N.E.B.U.L.A. provides the following Account types:
<br /><br />

| Account | Description | Identifier | Usable By | Transaction Logging? |
| --- | --- | --- | --- | --- | 
| Member Accounts | Individual user accounts. Users can spend their balances in the store. | Discord User ID | Discord User | No |
| Clan Accounts | Balances available to Clan Leaders to use within their Clans. | Clan Tag | Clan Leader/Co-Leaders | Yes |
| Global Accounts | Administrative accounts created for Guild purposes. | Admin ID | Bank Admins | Yes |

<h3>Shop</h3>
Unlike Bank Accounts, N.E.B.U.L.A. Shops are server-unique. Discord Servers using N.E.B.U.L.A. can create items for their server in the Store. N.E.B.U.L.A. provides the following item types:
<br /><br />

| Type | Description |
| --- | --- |
| Basic | An item that is added to a User's Inventory upon purchase. | 
| Role | Assigns (or removes) an associated role. |
| Random | Randomly provides an item from a selected list. |
| Redeemable | An item that is added to a User's Inventory, and available for redemption. |