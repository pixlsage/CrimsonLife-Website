<script>
    export var name = "";
    export var username = "";
    export var lives = 3;
    export var season = "";
    export var colour = "";
    let imageAttempt = 0;

    let internalName = name.toLowerCase();

    function getPlayerColour(lives) {
        if (lives >= 4) {
            colour = "dgreen"
            return "darkGreenLife"
        } else if (lives === 3) {
            colour = "green"
            return "greenLife"
        } else if (lives === 2) {
            colour = "yellow"
            return "yellowLife"
        } else if (lives == 1) {
            colour = "red"
            return "redLife"
        } else if (lives === -1) {
            colour = "red"
            return "crimson"
        } else {
            return "noLives"
        }
    }

    function handleImageError(e) {
        const img = e.currentTarget;

        imageAttempt += 1;

        if (imageAttempt === 1) {
            img.src = `/players/${internalName}/${internalName}-${season}.png`;
        } else if (imageAttempt === 2) {
            img.src = `/players/${internalName}/${internalName}-${colour}.png`;
        } else if (imageAttempt === 3) {
            img.src = `/players/${internalName}/${internalName}.png`;
        } else {
            img.src = `/players/placeholder.png`;
        }
    }
</script>

<a href={`/players/${internalName}`}>
    <span class="player-ref">
        <img
            src={`/players/${internalName}/${internalName}-${season}-${colour}.png`}
            on:error={handleImageError}
            alt={name}
            class="player-icon"
        />
        <span class={getPlayerColour(lives)}>{username || name}</span>
    </span>
</a>

<style>
    .player-ref {
        display: inline-flex;
        align-items: center;
        gap: 0.2rem;
        vertical-align: -0.35rem;
        line-height: 1;
    }

    .player-icon {
        display: block;
        width: 1.4em;
        height: 1.4em;
        object-fit: contain;
    }
</style>