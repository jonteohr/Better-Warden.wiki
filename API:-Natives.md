# Natives
**betterwarden.inc**
* [IsClientWarden](#IsClientWarden)
* [WardenExists](#WardenExists)
* [SetWarden](#SetWarden)
* [RemoveWarden](#RemoveWarden)
* [GetCurrentWarden](#GetCurrentWarden)
* [GetTeamAliveClientCount](#GetTeamAliveClientCount)

**cmenu.inc**
* [IsEventDayActive](#IsEventDayActive)
* [IsHnsActive](#IsHnsActive)
* [IsGravFreedayActive](#IsGravFreedayActive)
* [IsWarActive](#IsWarActive)
* [IsFreedayActive](#IsFreedayActive)
* [ClientHasFreeday](#ClientHasFreeday)
* [GiveClientFreeday](#GiveClientFreeday)
* [RemoveClientFreeday](#RemoveClientFreeday)
* [SetClientBeacon](#SetClientBeacon)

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
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If successful
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>if(IsClientWarden(client)) {
>	return;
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
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TRUE</kbd> - If successful
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>if(WardenExists) {
>	return;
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
>int client = -1;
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
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>CLIENT</kbd> - Client index of the current warden.
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnWardenCreated(int client) {
>	int warden = GetCurrentWarden();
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
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>TEAM</kbd> - Team index number.
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>COUNT</kbd> - Number of alive players.
		</td>
	</tr>
</table>

>#### Example
>```sourcepawn
>public void OnMapStart() {
>	int team1 = GetTeamAliveClientCount(CS_TEAM_T);
>}
>```