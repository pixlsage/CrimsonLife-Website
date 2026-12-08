<script lang="ts">
    import PlayerCard from '$lib/components/playerCard.svelte';
	import TeamCard from '$lib/components/teamCard.svelte';
    import PlayerRef from '$lib/components/playerRef.svelte';
    import playerData from '$lib/data/players.json';
    import teamData from '$lib/data/TLteams.json';
    let showTeams = false;
    let showGimmick = false;
    let showS1 = false;
    let showS2 = false;
    let showS3 = false;
    let showS4 = false;

    const seasonPlayers = playerData.filter(player =>
        player.seasonCheck.includes("CTL")
    );

    function getPlayer(name: string) {
        return playerData.find(p => p.name === name);
    };
</script>

<div style="margin: 1rem;">
    <div class="logo mb-5">
        <img src="/CTL-logo.png" class="series-logo" alt="third life logo">
    </div>
    <br>
    <div class="info" style="text-align:center">
    <h1 class="montserrat" style="text-align:center">INFO</h1>
    <h3 style="text-align:center">
    Start Date: 18 Oct 2026<br>End Date: 15 Nov 2026<br>Winner: ???<br>
    <a href="/seasons/thirdlife/lore">Lore Page</a><br>
    </h3>
    </div>

    <br><h1 class="montserrat" style="text-align:center">PLAYERS</h1><br>
    <div class="playerGrid m-10">
        {#each seasonPlayers as player}
            <PlayerCard
                name={player.name}
                username={player.username}
                lives={player.lives}
                placement={player.placement}
                seasons={player.seasons}
                season={true}
                series="thirdlife"
            />
        {/each}
    </div>

    <br><h1 class="montserrat" style="text-align:center">TEAMS</h1><br>
    <div style="text-align: center"><button
        on:click={() => showTeams = !showTeams}
        aria-expanded={showTeams}
    > {showTeams ? "Hide Teams" : "Show Teams"}</button></div>
    {#if showTeams}
        <br>
        <div class="teams">
        {#each teamData as team}
            <TeamCard teamName={team.teamName} notes={team.notes}>
            {#each team.players as playerName}
                {#if getPlayer(playerName)}
                <PlayerCard {...getPlayer(playerName)} season={true} series="thirdlife"/>
                {:else}
                <p>Player not found: {playerName}</p>
                {/if}
            {/each}
            </TeamCard>
        {/each}
        </div>
    {/if}

    <br><h1 class="montserrat" style="text-align:center">GIMMICK</h1><br>
    <div style="text-align: center"><button on:click={() => showGimmick = !showGimmick} aria-expanded={showGimmick}> {showGimmick ? "Hide Gimmick" : "Show Gimmick"}</button></div>
    {#if showGimmick}
        <br>
        <div style="text-align: center">
            <p style="text-align:center">Players on one life are able to use abilities with a 20 minute duration and cooldown:<br>
                <span class="rage">RAGE - 20% increased attack damage</span><br>
                <span class="vigor">VIGOR - 5 absorption hearts given three times over the duration</span><br>
                <span class="sense">SENSE - See the name and location of your closest player</span><br>
                If a player fails to get a kill using an ability, they are punished until they next get a kill or their cooldown ends.<br>
                Getting a kill with an ability gives you two points, and getting one without gives you three.<br>
                Reaching eight points restores a life and resets your ability, cooldown, and points.
            </p>
        </div>
    {/if}

    <br><h1 class="montserrat" style="text-align:center">EVENTS</h1>
    <h2 class="montserrat" style="text-align:center">Session 1</h2>
    <div style="text-align: center"><button on:click={() => showS1 = !showS1} aria-expanded={showS1}> {showS1 ? "Hide S1 Summary" : "Show S1 Summary"}</button></div>
    {#if showS1}
        <div style="line-height: 1.8">
        <p style="text-align: center">
            <PlayerRef name="Scarlett" lives={3} season="thirdlife" /> steals the enchanting table from spawn<br>
            <PlayerRef name="Flamango" username="Flamango37" lives={3} season="thirdlife"/> was shot by Pillager<br>
            <PlayerRef name="Savi" lives={3} season="thirdlife" />, <PlayerRef name="Rei" lives={3} season="thirdlife" /> and <PlayerRef name="Yuso" lives={3} season="thirdlife" /> form the <strong>Grase Kingdom</strong><br>
            <PlayerRef name="Genius" lives={3} season="thirdlife" /> and <PlayerRef name="Sam" lives={3} season="thirdlife" /> form <strong>The Dutch</strong><br>
            <PlayerRef name="Spade" lives={3} season="thirdlife" /> and <PlayerRef name="Misty" lives={3} season="thirdlife" /> form <strong>The Gold Diggers</strong><br>
            <PlayerRef name="Misty" username="ChampionofSpades" lives={3} season="thirdlife" /> fell from a high place<br>
            <PlayerRef name="Genius" lives={3} season="thirdlife" /> begins building <strong>The Dutch</strong>'s base<br>
            <PlayerRef name="Polar" username="typolar" lives={3} season="thirdlife" /> tried to swim in lava<br>
            <PlayerRef name="Polar" lives={2} season="thirdlife" /> begins building his base<br>
            <PlayerRef name="Spade" username="vc_spade" lives={3} season="thirdlife" /> fell from a high place<br>
            <PlayerRef name="Pooch" lives={3} season="thirdlife" /> joins <strong>The Dutch</strong><br>
            <PlayerRef name="Scarlett" username="SxarI3tt" lives={3} season="thirdlife" /> fell from a high place<br>
            <PlayerRef name="Rei" lives={3} season="thirdlife" /> and <PlayerRef name="Yuso" lives={3} season="thirdlife" /> begin building the <strong>Grase Kingdom</strong>'s base<br>
            <PlayerRef name="Card" lives={3} season="thirdlife" /> begins building <strong>Skynot</strong><br>
            <PlayerRef name="Gekko" username="HubrisGekko" lives={3} season="thirdlife" /> burned to death<br>
            <PlayerRef name="Gekko" lives={2} season="thirdlife" /> begins building <strong>The Saloon</strong><br>
            <strong>The Dutch</strong> hire <PlayerRef name="Misty" lives={2} season="thirdlife" /> to do work for them in exchange for gold<br>
            <PlayerRef name="Pix" lives={3} season="thirdlife" /> claims an area to build in<br>
            <PlayerRef name="Gekko" lives={2} season="thirdlife" /> and <PlayerRef name="Wes" lives={3} season="thirdlife" /> form <strong>The Cowboys</strong><br>
            <PlayerRef name="Mana" lives={3} season="thirdlife" />, <PlayerRef name="Kibiyo" lives={3} season="thirdlife" /> and <PlayerRef name="Aero" lives={3} season="thirdlife" /> form <strong>The Hustlers</strong><br>
            <PlayerRef name="Mana" lives={3} season="thirdlife" /> begins building <strong>The Hustlers</strong>' base<br>
            <PlayerRef name="Ben" lives={3} season="thirdlife" /> and <PlayerRef name="Card" lives={3} season="thirdlife" /> form the <strong>Skylanders</strong><br>
            <PlayerRef name="Wes" username="Akamane55" lives={3} season="thirdlife" /> was slain by <PlayerRef name="Spade" username="vc_spade" lives={2} season="thirdlife" /> ~ as revenge for killing its villagers<br>
            <PlayerRef name="Polar" lives={2} season="thirdlife" />, <PlayerRef name="Flamango" lives={2} season="thirdlife" /> and <PlayerRef name="Prosperity" lives={3} season="thirdlife" /> form <strong>Polar's Polers</strong><br>
            <PlayerRef name="John" lives={3} season="thirdlife" /> begins building <strong>The Carving Shack</strong><br>
            <PlayerRef name="Pix" lives={3} season="thirdlife" /> and <PlayerRef name="Genius" lives={3} season="thirdlife" /> hold a meeting for Genius' birthday and his announcement of the Farming Podcast<br>
        </p>
        </div>
    {/if}
    <h2 class="montserrat" style="text-align:center">Session 2</h2>
    <div style="text-align: center"><button on:click={() => showS2 = !showS2} aria-expanded={showS2}> {showS2 ? "Hide S2 Summary" : "Show S2 Summary"}</button></div>
    {#if showS2}
        <div style="line-height: 1.8">
        <p style="text-align: center">
            The enchanting table is replaced at spawn due to <PlayerRef name="Scarlett" lives={2} season="thirdlife" />'s absence<br>
            <strong>The Dutch</strong>'s base is expanded<br>
            <PlayerRef name="Pooch" lives={3} season="thirdlife" /> builds the <strong>Grounded Dutchman</strong><br>
            <PlayerRef name="Pix" lives={3} season="thirdlife" /> builds the <strong>Crimson Watchtower</strong><br>
            <PlayerRef name="Spade" lives={2} season="thirdlife" /> steals the enchanter from spawn<br>
            <PlayerRef name="Pooch" username="PoochtheDog101" lives={3} season="thirdlife" /> fell from a high place ~ killed by <PlayerRef name="Wes" lives={2} season="thirdlife" /> using a trap<br>
            <PlayerRef name="Mana" lives={3} season="thirdlife" /> builds <strong>The Hustlers</strong>' base<br>
            <PlayerRef name="Genius" username="Genius_3" lives={3} season="thirdlife" /> tried to swim in lava ~ killed by <PlayerRef name="Spade" lives={2} season="thirdlife" /> using a trap<br>
            <PlayerRef name="Hobbbs" lives={3} season="thirdlife" /> drowned<br>
            <PlayerRef name="Aero" username="Aerorolsa" lives={3} season="thirdlife" /> fell from a high place ~ off the Crimson Watchtower<br>
            <PlayerRef name="Aero" username="Aerorolsa" lives={2} season="thirdlife" /> fell from a high place ~ failed a self-challenged bucket clutch off the Crimson Watchtower<br>
            Bets for the first red are collected by <strong>The Hustlers</strong> (nobody won)<br>
            <PlayerRef name="Genius" lives={2} season="thirdlife" /> records episode 1 of the Farming Podcast with <PlayerRef name="Pix" lives={3} season="thirdlife" /><br>
            <PlayerRef name="Misty" username="ChampionofSpades" lives={2} season="thirdlife" /> fell from a high place ~ killed by <PlayerRef name="Spade" lives={2} season="thirdlife" /> using a minecart ride trap<br>
            <PlayerRef name="Hobbbs" lives={2} season="thirdlife" /> fell from a high place ~ killed by <PlayerRef name="Spade" lives={2} season="thirdlife" /> using the same minecart trap<br>
            <PlayerRef name="Flamango" lives={2} season="thirdlife" /> begins building the glass dome around <strong>Polar's Polers</strong>' base<br>
            <PlayerRef name="Card" lives={3} season="thirdlife" /> builds the wedding area<br>
            <PlayerRef name="Aero" lives={1} season="thirdlife" /> makes a trap at the wedding area<br>
            <PlayerRef name="John" username="Stack_o_nhoj" lives={3} season="thirdlife" /> was slain by <PlayerRef name="Misty" username="ChampionofSpades" lives={1} season="thirdlife" /><br>
            <PlayerRef name="Spade" username="vc_spade" lives={2} season="thirdlife" /> was impaled on a stalagmite while fighting <PlayerRef name="Wes" username="Akamane55" lives={2} season="thirdlife" /> ~ using <PlayerRef name="Aero" lives={1} season="thirdlife" />'s trap at the wedding area<br>
            <PlayerRef name="Wes" username="Akamane55" lives={2} season="thirdlife" /> was doomed to fall by <PlayerRef name="Spade" username="vc_spade" lives={1} season="thirdlife" /><br>
            <PlayerRef name="Pix" username="pixlsage" lives={3} season="thirdlife" /> was slain by <PlayerRef name="Spade" username="vc_spade" lives={1} season="thirdlife" /><br>
            <PlayerRef name="Spade" username="vc_spade" lives={2} season="thirdlife" /> gains a life and becomes yellow<br>
        </p>
        </div>
    {/if}
    <h2 class="montserrat" style="text-align:center">Session 3</h2>
    <div style="text-align: center"><button on:click={() => showS3 = !showS3} aria-expanded={showS3}> {showS3 ? "Hide S3 Summary" : "Show S3 Summary"}</button></div>
    {#if showS3}
        <div style="line-height: 1.8">
        <p style="text-align: center">
            A wedding takes place between <PlayerRef name="Prosperity" lives={3} season="thirdlife" /> and <PlayerRef name="Card" lives={3} season="thirdlife" /><br>
            <PlayerRef name="Ben" username="FeebleBrush162" lives={3} season="thirdlife" /> was slain by <PlayerRef name="Misty" username="ChampionofSpades" lives={1} season="thirdlife" /><br>
            <PlayerRef name="Misty" lives={2} season="thirdlife" /> gains a life and becomes yellow<br>
            <PlayerRef name="Aquorn" lives={3} season="thirdlife" />, <PlayerRef name="Scarlett" lives={2} season="thirdlife" /> and <PlayerRef name="Suga" lives={3} season="thirdlife" /> form the <strong>Cursed Girls</strong><br>
            <PlayerRef name="Spade" username="vc_spade" lives={2} season="thirdlife" /> fell from a high place<br>
            <PlayerRef name="Spade" username="vc_spade" lives={1} season="thirdlife" /> drowned while trying to fight <PlayerRef name="Card" username="CardinalVII" lives={3} season="thirdlife" /><br>
            <strong><PlayerRef name="Spade" lives={0} season="thirdlife" /> is eliminated in 24th place</strong><br>
            <PlayerRef name="Misty" lives={2} season="thirdlife" /> joins <strong>The Cowboys</strong><br>
            <PlayerRef name="Genius" username="Genius_3" lives={2} season="thirdlife" /> tried to swim in lava ~ killed by <PlayerRef name="Wes" lives={1} season="thirdlife" /> using a trap in the recording studio<br>
            <PlayerRef name="Pix" lives={2} season="thirdlife" /> and <PlayerRef name="Genius" lives={1} season="thirdlife" /> rebuild the recording studio<br>
            <PlayerRef name="Suga" username="chaotic_Suga" lives={3} season="thirdlife" /> fell from a high place<br>
            <PlayerRef name="Genius" lives={1} season="thirdlife" /> records episode 2 of the Farming Podcast with <PlayerRef name="Rei" lives={3} season="thirdlife" /> and <PlayerRef name="Gekko" lives={2} season="thirdlife" /><br>
            <PlayerRef name="Wes" lives={-1} season="thirdlife" /> uses <span class="sense">SENSE</span>, but doesn't get a kill<br>
            <PlayerRef name="Scarlett" username="SxarI3tt" lives={2} season="thirdlife" /> burned to death<br>
            <PlayerRef name="Mana" username="Manahhhh" lives={3} season="thirdlife" /> was slain by <PlayerRef name="Wes" username="Akamane55" lives={1} season="thirdlife" /> ~ with help from <PlayerRef name="Scarlett" lives={1} season="thirdlife" /><br>
            <PlayerRef name="Wes" lives={2} season="thirdlife" /> gains a life and becomes yellow<br>
            <PlayerRef name="Savi" username="SaviMatteo2810" lives={3} season="thirdlife" /> was slain by <PlayerRef name="Scarlett" username="SxarI3tt" lives={1} season="thirdlife" /><br>
            <PlayerRef name="Pix" username="pixlsage" lives={2} season="thirdlife" /> tried to swim in lava<br>
            <PlayerRef name="Wes" username="Akamane55" lives={2} season="thirdlife" /> fell from a high place<br>
        </p>
        </div>
    {/if}
    <h2 class="montserrat" style="text-align:center">Session 4</h2>
    <div style="text-align: center"><button on:click={() => showS4 = !showS4} aria-expanded={showS4}> {showS4 ? "Hide S4 Summary" : "Show S4 Summary"}</button></div>
    {#if showS4}
        <div style="line-height: 1.8">
        <p style="text-align: center">
            <PlayerRef name="Sam" username="SamStrange7" lives={3} season="thirdlife" /> suffocated in a wall ~ from his own stasis chamber<br>
            <PlayerRef name="Yuso" username="SweetyYuso" lives={3} season="thirdlife" /> hit the ground too hard ~ while being chased by <PlayerRef name="Wes" lives={1} season="thirdlife" /> and <PlayerRef name="Pix" lives={1} season="thirdlife" /><br>
            <PlayerRef name="Wes" lives={-1} season="thirdlife" /> uses <span class="rage">RAGE</span><br>
            <PlayerRef name="Pix" lives={-1} season="thirdlife" /> uses <span class="rage">RAGE</span><br>
            <PlayerRef name="Ben" username="FeebleBrush162" lives={2} season="thirdlife" /> was slain by <PlayerRef name="Wes" username="Akamane55" lives={-1} season="thirdlife" />
            <PlayerRef name="Wes" lives={2} season="thirdlife" /> gains a life and becomes yellow<br>
            <PlayerRef name="Wes" username="Akamane55" lives={2} season="thirdlife" /> was obliterated by a sonically charged shriek<br>
            <PlayerRef name="Wes" lives={-1} season="thirdlife" /> uses <span class="rage">RAGE</span>, but doesn't get a kill<br>
            <PlayerRef name="Pooch" username="PoochtheDog101" /> was slain by <PlayerRef name="Pix" username="pixlsage" lives={-1} season="thirdlife" /> using [Crimson Blade]<br>
            <PlayerRef name="Ben" lives={1} season="thirdlife" /> gives the enchanting table to <PlayerRef name="John" lives={2} season="thirdlife" /><br>
            <PlayerRef name="Wes" lives={-1} season="thirdlife" /> uses <span class="vigor">VIGOR</span>, but doesn't get a kill<br>
            <PlayerRef name="Pix" lives={-1} season="thirdlife" /> uses <span class="rage">RAGE</span><br>
            <PlayerRef name="Rei" username="Sherbiscute" lives={3} season="thirdlife" /> was slain by <PlayerRef name="Pix" username="pixlsage" lives={-1} season="thirdlife" /> using [Crimson Blade]<br>
            <PlayerRef name="Pix" lives={-1} season="thirdlife" /> uses <span class="vigor">VIGOR</span>, but doesn't get a kill<br>
        </p>
        </div>
    {/if}

    <br>
</div>

<style>
    .logo {
        width: 100%;
    }

    .series-logo {
        display: block;
        width: 256px;
        margin-left: auto;
        margin-right: auto;
    }
</style>