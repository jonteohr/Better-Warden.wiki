# Natives
* [IsClientWarden](#IsClientWarden)
* [WardenExists](#WardenExists)
* [SetWarden](#SetWarden)
* [RemoveWarden](#RemoveWarden)
* [GetCurrentWarden](#GetCurrentWarden)
* [GetTeamAliveClientCount](#GetTeamAliveClientCount)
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
>```
>if(IsClientWarden(client)) {
>	return;
>}
>```