# Forwards
* [OnWardenDeath](#OnWardenDeath)
* [OnWardenCreated](#OnWardenCreated)
* [OnWardenDisconnect](#OnWardenDisconnect)
* [OnWardenRetire](#OnWardenRetire)
* [OnAdminRemoveWarden](#OnAdminRemoveWarden)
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
		<td colspan="2"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client index
		</td>
	</tr>
</table>

### Example
> `public void OnWardenDeath(int client);`