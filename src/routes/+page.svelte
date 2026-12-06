<script>
    import vinyl from "#lib/assets/vinyl.png"
</script>

<div class="greeting">
    <div class="figure" style:overflow="clip">
        <img src={vinyl} alt="" style:width="100%" style:aspect-ratio="1/1">
        <p class="caption">Figure 1: A spinning vinyl.</p>
    </div>
    <div class="introduction">
        <article class="content">
            <h1 style:line-height="1.5lh">/ɪvˈɑn rudʌmʲˈɵtkʲin/</h1>
            <h2 class="word-class">noun</h2>
            <p>
                A 16 years-old software enthusiast, fascinated by computers since
                the age of eleven, simulteneously learning art and music.
            </p>
            <p>Open for jobs, please reach out!</p>
            <p class="caption">&mdash; Merriam Webster Dictionary</p>
        </article>
        <div style:display="flex" style:flex-wrap="wrap" style:gap="0.5rem" style:margin-top="1rem">
            <a href="https://github.com/Manchick0">GitHub</a>
            <a href="https://modrinth.com/user/Manchick">Modrinth</a>
            <a href="mailto:manchiking@gmail.com">Contact</a>
        </div>
    </div>
</div>

<style>
    @keyframes --spin {
        0% {
            rotate: 0deg;
        }
        100% {
            rotate: 360deg;
        }
    }

    .greeting {
        display: flex;
        padding-inline: 5rem;
        box-sizing: border-box;
        gap: 6rem;
        flex-direction: row;
        align-items: center;
        justify-content: center;
        height: 100%;
        width: 100%;

        @media (orientation: portrait) {
            padding-inline: 1rem;
            flex-direction: column;
            gap: 2rem;
        }
    }

    .figure {
        display: flex;
        flex-direction: column;
        align-items: center;
        width: 40%;

        @media (orientation: portrait) {
            width: 100%;
        }
    }

    .introduction {
        display: flex;
        width: 40%;
        justify-content: center;
        flex-direction: column;

        @media (orientation: portrait) {
            width: 100%;
        }
    }

    .word-class {
        background-color: #f5c13220;
        color: #fff49f;
        padding: 0.25rem 0.5rem;
        border-radius: 0.5rem;
        width: fit-content;
    }

    .content {
        width: 60%;
        line-height: 1.2lh;

        @media (orientation: portrait) {
            width: 100%;
        }
    }

    img {
        animation-name: --spin;
        animation-duration: 3s;
        animation-timing-function: linear;
        animation-iteration-count: infinite;
    }

    a {
        background-color: #0f0f0f;
        border: 1px solid #1f1f1f;
        transition: background-color 0.15s linear,
                    border-color 0.15s linear,
                    color 0.15s linear;
        text-decoration: none;
        border-radius: 1rem;
        color: #efefef;
        padding: 0.75rem 1rem;

        &:hover {
            background-color: #efefef;
            border-color: #efefef;
            color: #1f1f1f;

            &::after {
                translate: 0 -0.2rem;
            }
        }
    }

    a::after {
        display: inline-block;
        content: "↗";
        padding-left: 0.5rem;
        transition: translate 0.15s linear;
    }
</style>
