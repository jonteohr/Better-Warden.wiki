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