<script lang="ts">
    import playerData from '$lib/data/players.json';
    const player = playerData.find(p => p.name === "sam")
    import PlayerRef from '$lib/components/playerRef.svelte';

    const skins = [
      {
        name: "Default",
        file: "sam",
      },
      {
        name: "Third Life - Green",
        file: "sam-thirdlife-green",
      },
      {
        name: "Third Life - Yellow",
        file: "sam-thirdlife",
      }
    ]

    let selectedSkin = $state(skins[0]);
</script>

<div class="player-profile">

  <a href="https://namemc.com/skin/c9ecf443184f5cf3">
  <img src="/players/{player.name}/{player.name}.png" alt="{player.name}" class="profile-img" />
  </a>

  <div class="profile-info">
    <h2 class="montserrat player-text-name">{player.name.toUpperCase()}</h2>
    <p>Username: {player.username}</p>
    <p>Former Name(s): None</p>
    <p>Pronouns: he/him</p>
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
<h2 class="montserrat player-text-subtitle" style="text-align: center">Other Skins</h2>
<div class="skin-list">
  <figure class="skin">
    <a href="https://namemc.com/skin/ef88257ff12135db">
    <img src="/players/thirdlife/sam.png" alt="third life skin"></a>
    <figcaption style="margin-top: 0.5rem">Third Life</figcaption>
  </figure>
</div>
<br>
<br>
<h2 class="montserrat player-text-subtitle" style="text-align: center">Seasons</h2>
<div class="season-grid">
  <div class="season-info">
    <h2 class="montserrat player-text-subtitle">Crimson Third Life</h2>
    <p>Placement: N/A<br>
    Team: The Dutch</p>
    <ul class="bullet-list">
      <li><strong>[S1]</strong> Formed <strong>The Dutch</strong> with <PlayerRef name="Genius" lives={3} season="thirdlife" /></li>
      <li><strong>[S1]</strong> Invited <PlayerRef name="Pooch" lives={3} season="thirdlife" /> to join <strong>The Dutch</strong> after caving</li>
      <li><strong>[S1]</strong> Gave a diamond to <PlayerRef name="Polar" lives={2} season="thirdlife" /> in exchange for a potato</li>
      <li><strong>[S3]</strong> Became allies with <PlayerRef name="Pix" lives={2} season="thirdlife" /></li>
      <li><strong>[S3]</strong> Gambled with <PlayerRef name="Mana" lives={3} season="thirdlife" /> to get <PlayerRef name="Genius" lives={1} season="thirdlife" />'s soul back, and won</li>
      <li><strong>[S4]</strong> <PlayerRef name="Sam" username="SamStrange7" lives={3} season="thirdlife" /> suffocated in a wall ~ from his own stasis chamber</li>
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