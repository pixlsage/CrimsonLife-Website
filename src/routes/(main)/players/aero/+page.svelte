<script lang="ts">
    import playerData from '$lib/data/players.json';
    const player = playerData.find(p => p.name === "aero")
    import PlayerRef from '$lib/components/playerRef.svelte';

    const skins = [
      {
        name: "Default",
        file: "aero",
      },
      {
        name: "Green",
        file: "aero-green",
      },
      {
        name: "Yellow",
        file: "aero-yellow",
      },
      {
        name: "Red",
        file: "aero-red",
      }
    ]

    let selectedSkin = $state(skins[0]);
</script>

<div class="player-profile">

  <a href="https://namemc.com/skin/764b4d24d06828bc">
  <img src="/players/{player.name}/{player.name}.png" alt="{player.name}" class="profile-img" />
  </a>

  <div class="profile-info">
    <h2 class="montserrat player-text-name">{player.name.toUpperCase()}</h2>
    <p>Username: {player.username}</p>
    <p>Former Name(s): None</p>
    <p>Pronouns: she/her</p>
    <p>Season(s): {player.seasonCheck.join(", ")}</p>
    <p>Average Placement: N/A</p>
  </div>
</div>
<br>
<br>
<h2 class="montserrat player-text-subtitle" style="text-align: center; margin-bottom: 0.5rem;">Skins</h2>
<div class="skin-selector">
  <div style="height: 350px;">
    <img src="/players/{player.name}/{selectedSkin.file}.gif" alt="{player.name} - {selectedSkin.name}" height="350"/>
  </div>
  <div class="skin-buttons">
    {#each skins as skin}
      <button
        class:active={selectedSkin.file === skin.file}
        onclick={() => selectedSkin = skin}
        aria-label={skin.name + " skin"}
        aria-pressed={selectedSkin.file === skin.file}>
        <img src="/players/{player.name}/{skin.file}.png" alt="" width="40"/>
      </button>
    {/each}
  </div>
</div>
<br>
<br>
<h2 class="montserrat player-text-subtitle" style="text-align: center">Seasons</h2>
<div class="season-grid">
  <div class="season-info">
    <h2 class="montserrat player-text-subtitle">Crimson Third Life</h2>
    <p>Placement: N/A<br>
    Team: The Hustlers</p>
    <ul class="bullet-list">
      <li><strong>[S1]</strong> Formed <strong>The Hustlers</strong> with <PlayerRef name="Mana" lives={3} season="thirdlife" /> and <PlayerRef name="Kibiyo" lives={3} season="thirdlife" /></li>
      <li><strong>[S2]</strong> <PlayerRef name="Aero" username="Aerorolsa" lives={3} season="thirdlife" /> fell from a high place ~ off the Crimson Watchtower</li>
      <li><strong>[S2]</strong> <PlayerRef name="Aero" username="Aerorolsa" lives={2} season="thirdlife" /> fell from a high place ~ failed self-challenged bucket clutch off the Crimson Watchtower</li>
      <li><strong>[S2]</strong> Made a trap at the wedding area, which is used by <PlayerRef name="Wes" lives={2} season="thirdlife" /> to kill <PlayerRef name="Spade" lives={2} season="thirdlife" /></li>
    </ul>
  </div>
</div>

<div>
  <br>
</div>

<style>
  .season-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(0, 1fr));
    gap: 20px;
  }

  @media (max-width: 768px) {
    .season-grid {
      grid-template-columns: 1fr;
    }
  }
</style>