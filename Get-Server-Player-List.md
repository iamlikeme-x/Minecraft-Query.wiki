#### Before you begin...

Get server player list can be used to get up to 3 different outputs: names, skins and heads.
It might be worth noting, however, that the more player heads/skins that need to be loaded, the slower your page will load. The effects of which could be considerable.

#### How does one choose what they get???
To return what you want, you need to pass into the function `getPlayerList();` three things:` $player_names, $player_heads and $player_skins`. All of which should contain a Boolean input.
So it looks a bit like this:

    `var = getPlayerList($player_names,$player_heads,$player_skins);`

Should you not input 3 Boolean values, so, for example, it looked like this: `getPlayerList(true,false);`, then it would default player skins to off.

**DEFAULT VALUES:**
* Player Names: `true`
* Player Heads: `false`
* Player Skins: `false`

#### Ok.... so what does it actualy output?
Because we believe that you should have the power to output the results how you want, the function returns a 2d array. The array contains only what you need, so for example, should you request Player Names only, you will get an array that looks like this:

    `[[mc_user1],[mc_user2],...]`

And should you want Player Heads and Player Names, you will get this:

    `[["<img src='https://mcapi.ca/avatar/2d/mc_user1/100' alt='$i' class='head'>", "mc_user1"], ...]`
