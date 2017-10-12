This page list the various commands server admins can use to deal with their players.

* /p forcedisband `partyname` (requires ban)

Disband a party

* /p forcejoin `partyname` (requires ban)

Join a party regardless of its active/request/private mode

* /p forcekick `playername` (requires kick)

Kick a player out of his party

Additionally, to spy on the party /squad messages ingame.
Grant yourself "pspy", all messages will be visible now.

If not, all messages are also logged regardless.
Party and squad chats can be identified with an extra [PARTY:`partyname`] tag in the front in the logs.

Additionally to prevent overwhelming nametags, I would suggest to include this in your minetest.conf

`unlimited_player_transfer_distance = false`

`player_transfer_distance = <max distance before player is hidden>`

This ensures that after a certain length, taken from `player_transfer_distance`, players including their nametags will no longer be visible.