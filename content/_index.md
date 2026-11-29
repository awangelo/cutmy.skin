+++
title = "Index"
template = "index.html"
+++

<p id="lastfm" style="display: flex; align-items: center; gap: 0.75em">
  <span><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="1em" height="1em" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" style="vertical-align: -0.125em"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/></svg> Last played: <a id="lastfm-track" href="https://www.last.fm/user/breachforums">see Last.fm</a></span>
</p>

<script>
  const LASTFM_PLACEHOLDER_COVER = "2a96cbd8b46e442fc41c2b86b821562f";
  fetch("https://lastfm-last-played.biancarosa.com.br/breachforums/latest-song")
    .then((response) => {
      if (!response.ok) throw new Error(`lastfm-last-played returned HTTP ${response.status}`);
      return response.json();
    })
    .then(({ track }) => {
      const link = document.getElementById("lastfm-track");
      link.textContent = `${track.name} by ${track.artist["#text"]}`;
      if (typeof track.url === "string" && track.url.startsWith("https://www.last.fm/")) {
        link.href = track.url;
      }
      const coverUrl = track.image?.find((image) => image.size === "large")?.["#text"];
      if (coverUrl?.startsWith("https://") && !coverUrl.includes(LASTFM_PLACEHOLDER_COVER)) {
        const cover = document.createElement("img");
        cover.src = coverUrl;
        cover.alt = `Cover of ${track.album?.["#text"] || track.name}`;
        cover.width = cover.height = 64;
        cover.style.borderRadius = "4px";
        cover.style.flexShrink = "0";
        document.getElementById("lastfm").prepend(cover);
      }
    })
    .catch((error) => console.error("Could not load last played song:", error));
</script>
