<p align="center">
<img width="300" height="300" src="https://i.imgur.com/Jvl69VC.jpg">
</p>

<h1>N.E.B.U.L.A.</h1>
<p align="center">
<i><b>N</b>anotech <b>E</b>nhanced <b>B</b>ot <b>U</b>nit & <b>L</b>eader's <b>A</b>ssistant</i>
</p>

Codenamed _Project G_, N.E.B.U.L.A. is the official name of the custom Discord Bot used by The Assassins Guild and the AriX Alliance, both Clash of Clans Communities. N.E.B.U.L.A. provides extensive capabilities for Clan Leaders to manage their Clans, in addition to custom features available to Community Members.

As a private bot, N.E.B.U.L.A. is not available for public use. The Project G repo contains the code components unique to N.E.B.U.L.A., and is available under the [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.en.html) license.

<h2>Overview</h2>
N.E.B.U.L.A. provides:
<ul>
<li>Clash of Clans API Connectivity using <a href="https://github.com/mathsman5133/coc.py">coc.py</a></li>
<li>Data Tracking (and Storage) for Players and Clans</li>
<li>User Commands in Discord</li>
</ul>

<h3>Commands</h3>
Majority of commands are available in both text-based format and as application commands ("slash commands"). Slash commands provide more depth and ease of use compared to text commands.
<br /><br />
The sub-sections of this Wiki provide detailed documentation for specific Commands.
<br /><br />
The default prefix for text commands is <u>$</u>.

<h3>Clan Management</h3>
N.E.B.U.L.A. distinguishes Clans in several categories. Categories are not mutually exclusive, and a Clan typically will belong to more than one (e.g. a Guild Clan is also a Registered Clan, and is typically used as a War League Clan as well).
<br /><br />

| Category | Description | Enabled Fields & Features |
| --- | --- | --- |
| Guild Clan | A Clan that has been conferred Guild status, being a full-member Clan of The Assassins Guild. | <ul><li>Single identified leader.</li><li>Promote/demote users in the Clan.</li><li>Custom Clan Description & Recruiting options.</li><li>Will show up in embedded Information & Application messages.</li></ul> |
| Registered Clan | A Clan that has been registered with unique identifiers. | <ul><li>Custom abbreviation to identify the Clan.</li><li>Clan Link can be retrieved with `$abbreviation`.</li><li>Custom Emoji to identify the Clan.</li><li>Will show up in embedded Information & Application messages.</li></ul> |
| War League Clan | A Clan that has been enabled for Clan War Leagues. | <ul><li>Available for selection and rostering in the CWL module.</li></ul> |
| Regular Clan | All other Clans. | n/a |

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

<h3>Player Management</h3>
Like Clans, Players are distinguished by category:
<br /><br />

| Category | Description | Enabled Fields & Features |
| --- | --- | --- |
| Clan Member | A Player registered to a Guild Clan as a full member. | <ul><li>Shows up in Clan Membership reports.</li><li>Able to be promoted/demoted.</li><li>Receives perks for Guild activity.</li><li>Receives linked Clan roles.</li></ul> |
| Registered Player | A Player registered to a Discord User recognized by N.E.B.U.L.A.. | <ul><li>Shows up in user-related activity/commands.</li><li>May receive limited number of perks for Guild activity.</li></ul> |
| Visiting Player | A non-Member Player currently in a Guild Clan. | <ul><li>Shows up in some membership reports.</li><li>May receive limited number of perks for Guild activity.</li></ul> |
| Regular Player | All other Players. | n/a |