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
		<td colspan="1"><b><sub>Parameters</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;<kbd>int CLIENT</kbd> - Client index
		</td>
		<td colspan="1"><b><sub>Returns</sub></b><br>
		&nbsp;&nbsp;&nbsp;&nbsp;Nothing
		</td>
	</tr>
</table>

>#### Example
>```
>public void OnWardenDeath(int client);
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
>```
>public void OnWardenCreated(int client);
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
>```
>public void OnWardenDisconnect(int client);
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
>```
>public void OnWardenRetire(int client);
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
>```
>public void OnAdminRemoveWarden(int client);
>```