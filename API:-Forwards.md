**betterwarden.inc**
* [OnWardenDeath](#OnWardenDeath)
* [OnWardenCreated](#OnWardenCreated)
* [OnWardenCreatedByAdmin](#OnWardenCreatedByAdmin)
* [OnWardenDisconnect](#OnWardenDisconnect)
* [OnWardenRetire](#OnWardenRetire)
* [OnAdminRemoveWarden](#OnAdminRemoveWarden)
* [OnWardenRemoved](#OnWardenRemoved)

**wardenmenu.inc**
* [OnCMenuOpened](#OnCMenuOpened)
* [OnEventDayCreated](#OnEventDayCreated)
* [OnEventDayAborted](#OnEventDayAborted)
* [OnHnsOver](#OnHnsOver)

**gangs.inc**
* [OnGangCreated](#OnGangCreated)
* [OnGangDisbanded](#OnGangDisbanded)
* [OnGangInvite](#OnGangInvite)
* [OnGangInviteAccepted](#OnGangInviteAccepted)
* [OnGangInviteDeclined](#OnGangInviteDeclined)
* [OnGangChat](#OnGangChat)
* [OnGangMemberLeave](#OnGangMemberLeave)
* [OnGangMemberKicked](#OnGangMemberKicked)

***

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnWardenDeath">OnWardenDeath</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called when the current warden dies.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnWardenDeath(int client) {
>	if(GetClientTeam(client) != CS_TEAM_CT)
>		MyFunction();
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnWardenCreated">OnWardenCreated</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called when a player becomes warden.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnWardenCreated(int client) {
>	if(!IsPlayerAlive(client))
>		ForcePlayerSuicide(client);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnWardenCreatedByAdmin">OnWardenCreatedByAdmin</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called when an admin sets a warden.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int ADMIN</kbd> - Admin client index<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnWardenCreatedByAdmin(int admin, int client) {
>	PrintToChatAll("%N made %N the warden!", admin, client);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnWardenDisconnect">OnWardenDisconnect</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called when the current warden disconnects.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnWardenDisconnect(int client) {
>	PrintToChatAll("The warden has disconnected..");
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnWardenRetire">OnWardenRetire</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called when the current warden retires by himself.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnWardenRetire(int client) {
>	PrintToChatAll("Warden has retired!");
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnAdminRemoveWarden">OnAdminRemoveWarden</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called when an admin removes the current warden by force.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int ADMIN</kbd> - Admin client index<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnAdminRemoveWarden(int admin, int client) {
>	ForcePlayerSuicide(client);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnWardenRemoved">OnWardenRemoved</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called when a warden is removed in any way.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Warden client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnWardenRemoved(int client) {
>	SlapPlayer(client, 0, true);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnCMenuOpened">OnCMenuOpened</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called when a warden opens the warden menu. Also called when a player becomes a warden if sm_cmenu_auto_open is set to 1.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnCMenuOpened(int client) {
>	PrintToChat(client, "You opened the menu.. Good job!");
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnEventDayCreated">OnEventDayCreated</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called when a event day is created.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnEventDayCreated() {
>	if(IsWarActive)
>		PrintToChatAll("Warden executed warday!");
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnEventDayAborted">OnEventDayAborted</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called when a event day is aborted.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnEventDayAborted() {
>	RemoveWarden();
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnHnsOver">OnHnsOver</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called when Hide and Seek is won.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnHnsOver() {
>	PrintToChatAll("HnS is now over");
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnGangCreated">OnGangCreated</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called once a gang is created by a client.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client ID of the creating entity<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>char[] GANG</kbd> - Name of the created gang
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnGangCreated(int client, const char[] gang) {
>	PrintToChatAll("%N created a gang named: %s", client, gang);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnGangDisbanded">OnGangDisbanded</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called once a gang leader disbands their gang.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>char[] GANG</kbd> - Name of the gang
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnGangDisbanded(const char[] gang) {
>	PrintToChatAll("%s was disbanded!", gang);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnGangInvite">OnGangInvite</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called once a gang invite was created and sent to another entity.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client ID of the invited entity<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int ADMIN</kbd> - Client ID of the admin entity<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>char[] GANG</kbd> - Name of the gang
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnGangInvite(int client, int admin, const char[] gang) {
>	PrintToChatAll("%N invited %N to join %s", admin, client, gang);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnGangInviteAccepted">OnGangInviteAccepted</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called once an invite has been accepted.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client ID of the entity<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int GANG</kbd> - ID of the gang
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnGangInviteAccepted(int client, int gang) {
>	PrintToChatAll("%N accepted an invite", client);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnGangInviteDeclined">OnGangInviteDeclined</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called once an invite has been declined.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client ID of the entity<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int GANG</kbd> - ID of the gang
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnGangInviteDeclined(int client, int gang) {
>	PrintToChatAll("%N declined an invite", client);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnGangChat">OnGangChat</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called once a gang-chat message was sent</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client ID of the entity<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>char[] MSG</kbd> - Message sent to chat<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>char[] GANG</kbd> - Name of the gang
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnGangChat(int client, const char[] msg, const char[] gang) {
>	PrintToServer("%N sent a message in gang-chat (%s): %s", client, gang, msg);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnGangMemberLeave">OnGangMemberLeave</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called once a gang member leaves their gang.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client ID of the entity<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>char[] GANG</kbd> - Name of the gang
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnGangMemberLeave(int client, const char[] gang) {
>	PrintToServer("%N left %s", client, gang);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="OnGangMemberKicked">OnGangMemberKicked</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Called once a gang member has been kicked from their gang.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client ID of the entity<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int ADMIN</kbd> - Client ID of the admin issuing the command<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>char[] GANG</kbd> - Name of the gang
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnGangMemberKicked(int client, int admin, const char[] gang) {
>	PrintToServer("%N kicked %N from gang %s", admin, client, gang);
>}
>```