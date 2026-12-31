# procinsh recordings

Explore Linux process activity in [procinsh](https://github.com/akawashiro/procinsh) SPACE. Open a replay link to download and play the recording in your browser. No installation is required.

## Linux compression pipeline

[Play in SPACE](https://akawashiro.github.io/procinsh-recordings/replay/space/?url=https%3A%2F%2Fakawashiro.github.io%2Fprocinsh-recordings%2Flinux-pipeline.json.gz) · [Download .json.gz](https://github.com/akawashiro/procinsh-recordings/releases/download/pipeline-v1/linux-pipeline.json.gz) · 16.4 MB download · 257 MB expanded · 195.6 seconds

[![SPACE replay of the Linux compression pipeline](linux-pipeline.png)](https://akawashiro.github.io/procinsh-recordings/replay/space/?url=https%3A%2F%2Fakawashiro.github.io%2Fprocinsh-recordings%2Flinux-pipeline.json.gz)

Follow the pipes from `tar` through two `gzip` processes to `sha256sum`. Look for CPU activity on the compressor, reads of kernel module files and new process IDs as the pipeline restarts.

```sh
while true; do
  tar cf - /usr/lib/modules | gzip -1 | gzip -d | sha256sum
done
```

Captured in a dedicated x86-64 QEMU/KVM guest running Ubuntu 26.04.1 LTS, Linux 7.0.0-48-generic, 4 vCPUs and 4 GiB RAM with [procinsh ab465a32](https://github.com/akawashiro/procinsh/commit/ab465a32).

SHA-256 of the compressed file is `4b65e6179b9aa72037cb44e1cb7af41702217cdca155d775ff1080416d417c6a`.

## Chromium and YouTube

[Play in SPACE](https://akawashiro.github.io/procinsh-recordings/replay/space/?url=https%3A%2F%2Fakawashiro.github.io%2Fprocinsh-recordings%2Fchromium-youtube.json.gz) · [Download .json.gz](https://github.com/akawashiro/procinsh-recordings/releases/download/chromium-youtube-v1/chromium-youtube.json.gz) · 19.7 MB download · 421 MB expanded · 101.5 seconds

Follow Chromium from an empty tab to YouTube playback in an Ubuntu 26.04.1 guest. Search for `17592` and press Enter to focus the renderer. Change the search to `chrome` to see its connections to the network, audio and GPU processes. Select a line to highlight its endpoints.

## Firefox and YouTube

[Play in SPACE](https://akawashiro.github.io/procinsh-recordings/replay/space/?url=https%3A%2F%2Fakawashiro.github.io%2Fprocinsh-recordings%2Ffirefox-youtube.json.gz) · [Download .json.gz](https://github.com/akawashiro/procinsh-recordings/releases/download/firefox-youtube-v1/firefox-youtube.json.gz) · 19.8 MB download · 426 MB expanded · 103.1 seconds

Follow Firefox from an empty tab to YouTube playback in an Ubuntu 26.04.1 guest. Pause at 5 seconds, search for `18775` and press Enter. Clear the search to see the surrounding processes. Watch Web Content change to Isolated Web Co as the page loads, then look for connections to RDD Process and Utility Process.

## Open a downloaded recording

Download a `.json.gz` file from [Releases](https://github.com/akawashiro/procinsh-recordings/releases) and drop it onto the [viewer](https://akawashiro.github.io/procinsh-recordings/replay/space/), or use **Load file**. Leave the file compressed. The browser reads it locally without uploading it.

## Share a replay

Use an HTTPS URL that allows anonymous browser requests from the viewer origin. When hosting on a different origin, enable CORS on the file and any redirects. The example uses the GitHub Pages copy of the release asset. The browser reads the entire recording before playback. Both compressed and expanded data must fit within 1 GiB each.

```js
const replay = new URL("https://akawashiro.github.io/procinsh-recordings/replay/space/");
replay.searchParams.set("url", "https://akawashiro.github.io/procinsh-recordings/linux-pipeline.json.gz");
console.log(replay.href);
```

Only share public URLs. Recordings can contain process arguments, paths, usernames and network addresses. Review the contents before publishing.
