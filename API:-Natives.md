**betterwarden.inc**
* [IsClientWarden](#IsClientWarden)
* [WardenExists](#WardenExists)
* [SetWarden](#SetWarden)
* [RemoveWarden](#RemoveWarden)
* [GetCurrentWarden](#GetCurrentWarden)
* [GetTeamAliveClientCount](#GetTeamAliveClientCount)
* [IsClientWardenAdmin](#IsClientWardenAdmin)

**wardenmenu.inc**
* [IsEventDayActive](#IsEventDayActive)
* [IsHnsActive](#IsHnsActive)
* [IsGravFreedayActive](#IsGravFreedayActive)
* [IsWarActive](#IsWarActive)
* [IsFreedayActive](#IsFreedayActive)
* [ClientHasFreeday](#ClientHasFreeday)
* [GiveClientFreeday](#GiveClientFreeday)
* [RemoveClientFreeday](#RemoveClientFreeday)
* [SetClientBeacon](#SetClientBeacon)
* [ExecWarday](#ExecWarday)
* [ExecFreeday](#ExecFreeday)
* [ExecHnS](#ExecHnS)
* [ExecGravday](#ExecGravday)

***

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="IsClientWarden">IsClientWarden</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Checks if the given client is currently warden.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If yes
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>if(IsClientWarden(client)) {
>	return Plugin_Handled;
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="WardenExists">WardenExists</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Checks if there currently is a warden.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If yes
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>if(WardenExists()) {
>	return Plugin_Handled;
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="SetWarden">SetWarden</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Makes the given client warden for the round.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If successful
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>int client;
>public void OnMapStart() {
>	SetWarden(client);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="RemoveWarden">RemoveWarden</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Removes the current warden.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If successful
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnMapEnd {
>	RemoveWarden();
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="GetCurrentWarden">GetCurrentWarden</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Fetch the current wardens' client index.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>CLIENT</kbd> - Client index of the current warden
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public fetchWarden() {
>	int warden = GetCurrentWarden();
>	return warden;
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="GetTeamAliveClientCount">GetTeamAliveClientCount</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Gets the amount of alive players in the specified team.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TEAM</kbd> - Team index number
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>COUNT</kbd> - Number of alive players
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnMapStart() {
>	int team1 = GetTeamAliveClientCount(CS_TEAM_T);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="IsClientWardenAdmin">IsClientWardenAdmin</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Checks if the client is a Better Warden admin</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If yes
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public Action command(int client, int args) {
>	if(!IsClientWardenAdmin(client)) {
>		return Plugin_Handled;
>	}
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="IsEventDayActive">IsEventDayActive</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Check if there is a event day currently active.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If yes
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>if(IsEventDayActive()) {
>	return Plugin_Handled;
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="IsHnsActive">IsHnsActive</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Check if a Hide and Seek game is running.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If yes
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>if(IsHnsActive()) {
>	return Plugin_Handled;
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="IsGravFreedayActive">IsGravFreedayActive</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Check if a Gravity Freeday is running.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If yes
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>if(IsGravFreedayActive()) {
>	return Plugin_Handled;
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="IsWarActive">IsWarActive</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Check if a warday is running.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If yes
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>if(IsWarActive()) {
>	return Plugin_Handled;
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="IsFreedayActive">IsFreedayActive</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Check if a freeday is running.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If yes
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>if(IsFreedayActive()) {
>	return Plugin_Handled;
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="ClientHasFreeday">ClientHasFreeday</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Check if the specified client already has a freeday.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If yes
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>if(ClientHasFreeday(client)) {
>	return Plugin_Handled;
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="GiveClientFreeday">GiveClientFreeday</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Give a client a freeday</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If successful
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>int client;
>if(WardenExists()) {
>	GiveClientFreeday(client);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="RemoveClientFreeday">RemoveClientFreeday</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Remove a client's freeday</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If successful
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>int client;
>if(!WardenExists()) {
>	RemoveClientFreeday(client);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="SetClientBeacon">SetClientBeacon</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Sets a beacon on a client. Just like the one in the SM Admin Menu.</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>CLIENT</kbd> - Client index<br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>beaconState</kbd> - State of the beacon
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If successful
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>int client;
>if(ClientHasFreeday(client)) {
>	SetClientBeacon(client, true);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="ExecWarday">ExecWarday</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Executes a warday. This will execute whether or not a game is already running. Make sure to check before with IsEventDayActive()!</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If successful
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnMapStart() {
>	ExecWarday();
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="ExecFreeday">ExecFreeday</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Executes a freeday. This will execute whether or not a game is already running. Make sure to check before with IsEventDayActive()!</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If successful
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnMapStart() {
>	ExecFreeday();
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="ExecHnS">ExecHnS</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Executes a HnS. This will execute whether or not a game is already running. Make sure to check before with IsEventDayActive()!</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>WINNERS</kbd> - Number of winners
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If successful
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnMapStart() {
>	ExecHnS(2);
>}
>```

<table border="1px">
	<tr>
		<th width="1%" colspan="2"><a name="ExecGravday">ExecGravday</a></th>
	</tr>
	<tr>
		<td style="text-align:center;" colspan="2"><sub><p align="center">Executes a Gravity Freeday. This will execute whether or not a game is already running. Make sure to check before with IsEventDayActive()!</p></sub></td>
	</tr>
	<tr>
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If successful
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnMapStart() {
>	ExecGravday();
>}
>```