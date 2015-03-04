# Commands

zanegort's commands are specified by strings that start with the bot's nickname. In other words, if the bot's nickname is "zanegort", it will listen to commands in the form "zanegort, &lt;cmd&gt;" or "zanegort: &lt;cmd&gt;". (As a special case, if the bot's name is **zanegort**, it will also respond to the nickname "zane".) zanegort current recognizes the following commands:

<table>
<tr>
<th>Command</th>
<th>Action</th>
</tr>
<tr>
<td><tt>web for $NICKNAME</tt></td>
<td>Returns <tt>$NICKNAME</tt>'s website</td>
</tr>
<tr>
<td><tt>github for $NICKNAME</tt></td>
<td>Returns <tt>$NICKNAME</tt>'s GitHub profile</td>
</tr>
<tr>
<td><tt>stack for $NICKNAME</tt></td>
<td>Returns <tt>$NICKNAME</tt>'s Stack Overflow profile</tt></td>
</tr>
<tr>
<td><tt>reddit for $NICKNAME</tt></td>
<td>Returns <tt>$NICKNAME</tt>'s Reddit profile</td>
</tr>
<tr>
<td><tt>set web to $URL</tt>
<td>Sets the sender's website to <tt>$URL</tt>.</td>
</tr>
<tr>
<td><tt>set github to $USERNAME</tt>
<td>Sets the sender's GitHub account to <tt>$USERNAME</tt>.</td>
</tr>
<tr>
<td><tt>set stack to $ID</tt>
<td>Sets the sender's Stack Overflow user ID to <tt>$ID</tt>.</td>
</tr>
<tr>
<td><tt>set reddit to $USERNAME</tt>
<td>Sets the sender's Reddit profile to <tt>$USERNAME</tt>.</td>
</tr>
<tr>
<td><tt>help</tt></td>
<td>Returns help information</td>
</tr>
</table>

# CTCP

zanegort will also respond to the following `/ctcp` commands:

<table>
<tr>
<th>CTCP</th>
<th>Action</th>
</tr>
<tr>
<td><tt>VERSION</tt></td>
<td>zanegort's version number
</tr>
<tr>
<td><tt>SOURCE</tt></td>
<td>URL to zanegort's source code</td>
</tr>
</table>