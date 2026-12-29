# Streamlink URL Resolver Action

A GitHub Composite Action that resolves a direct stream URL from a supported streaming page using [Streamlink](https://streamlink.github.io/), without downloading or playing the stream.

This is useful for workflows that need to:

- Extract a direct HLS or DASH playlist URL
- Pass a stream URL to another tool such as `ffmpeg`
- Check whether a stream is live
- Archive resolved URLs as workflow artifacts
- Integrate Streamlink into CI/CD pipelines

## How it works

The action installs Streamlink and runs:

```bash
streamlink --stream-url "<stream-url>" "<quality>"
```

Instead of opening a video player, Streamlink prints the resolved stream URL to standard output. The action captures that value and exposes it as the `stream-url` output.

## Requirements

- A GitHub Actions runner with Python 3 and `pip` available
- `ubuntu-latest`, `windows-latest`, or `macos-latest` runners are supported
- Network access from the runner to the target streaming service

## Installation

Copy the action into your repository:

```text
.github/
└── actions/
    └── streamlink-url/
        └── action.yml
```

Then reference it from a workflow with a relative path:

```yaml
- uses: ./.github/actions/streamlink-url
```

You can also publish this repository to GitHub Marketplace and reference it remotely:

```yaml
- uses: your-username/streamlink-url-action@v1
```

## Usage

### Basic example

```yaml
name: Resolve stream URL

on:
  workflow_dispatch:
    inputs:
      stream-url:
        description: Stream page URL
        required: true
        default: https://www.twitch.tv/somechannel

jobs:
  resolve:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Resolve stream URL
        id: streamlink
        uses: ./.github/actions/streamlink-url
        with:
          stream-url: ${{ inputs.stream-url }}

      - name: Print resolved URL
        run: echo "${{ steps.streamlink.outputs.stream-url }}"
```

### Save the URL as an artifact

```yaml
- name: Resolve stream URL
  id: streamlink
  uses: ./.github/actions/streamlink-url
  with:
    stream-url: https://www.twitch.tv/somechannel

- name: Write URL to file
  run: echo "${{ steps.streamlink.outputs.stream-url }}" > stream-url.txt

- name: Upload URL
  uses: actions/upload-artifact@v4
  with:
    name: stream-url
    path: stream-url.txt
```

### Use the URL with ffmpeg

```yaml
- name: Resolve stream URL
  id: streamlink
  uses: ./.github/actions/streamlink-url
  with:
    stream-url: https://www.twitch.tv/somechannel
    quality: best

- name: Download a short clip
  run: |
    ffmpeg -y -i "${{ steps.streamlink.outputs.stream-url }}" \
      -t 60 -c copy clip.ts
```

### Pin a Streamlink version

Pinning the version makes workflow runs reproducible:

```yaml
- uses: ./.github/actions/streamlink-url
  with:
    stream-url: https://www.twitch.tv/somechannel
    streamlink-version: "8.7.0"
```

Leave `streamlink-version` empty to install the latest release from PyPI.

### Select a specific quality

```yaml
- uses: ./.github/actions/streamlink-url
  with:
    stream-url: https://www.twitch.tv/somechannel
    quality: 720p
```

Common quality values include `best`, `worst`, `720p`, `1080p`, or an exact stream name reported by Streamlink.

## Inputs

| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `stream-url` | Page or stream URL to resolve | Yes | — |
| `quality` | Stream quality to select | No | `best` |
| `streamlink-version` | Streamlink version to install. Empty installs the latest release | No | `""` |
| `extra-args` | Additional Streamlink CLI arguments | No | `""` |

## Outputs

| Output | Description |
| --- | --- |
| `stream-url` | The resolved direct stream URL |

## Authentication

Some services require cookies or account authentication before Streamlink can resolve a stream. Pass credentials through `extra-args` using GitHub Actions secrets.

```yaml
- uses: ./.github/actions/streamlink-url
  with:
    stream-url: https://example.com/channel
    extra-args: >-
      --http-cookie "auth-token=${{ secrets.STREAM_AUTH_TOKEN }}"
```

Never commit cookies, tokens, or credentials to the repository. Store them as encrypted repository or organization secrets.

You can also pass other Streamlink CLI options through `extra-args`, for example:

```yaml
with:
  extra-args: >-
    --http-header "Referer=https://example.com"
    --http-cookie "session=${{ secrets.SESSION_COOKIE }}"
```

## Important limitations

### URLs expire

Most resolved stream URLs are signed and time-limited. They may stop working after a few minutes or hours. Resolve the URL and consume it in the same job whenever possible.

### Some streams require a player session

A small number of services issue URLs that only work with specific headers, cookies, or client fingerprints. In those cases, downloading or using the URL outside Streamlink may fail even though resolution succeeded.

### Geo-restrictions apply

The runner's IP address determines geo-restriction behavior. A stream available in your country may be blocked from a GitHub-hosted runner located elsewhere.

### Rate limits and terms of service

Respect the target service's terms of service, rate limits, and copyright rules. This action only resolves URLs; it does not grant rights to record or redistribute content.

## Troubleshooting

### `No plugin can handle URL`

Streamlink does not have a plugin for the supplied URL. Check the [Streamlink plugin list](https://streamlink.github.io/plugins.html) and confirm the URL format.

### `No playable streams found`

The channel may be offline, geo-blocked, or require authentication. Run the action with additional debugging output:

```yaml
with:
  stream-url: https://www.twitch.tv/somechannel
  extra-args: --loglevel debug
```

### `401 Unauthorized` or `403 Forbidden`

The service likely requires cookies, headers, or a different user agent. Add the required values through `extra-args` and repository secrets.

### Empty output

The action fails deliberately when Streamlink returns an empty URL. Check the job logs for Streamlink's error message and verify the input URL.

### Streamlink version conflicts

If the runner's Python environment already contains Streamlink, pin a version explicitly with `streamlink-version`. For fully isolated environments, consider running the action inside a container job.

## Security notes

- Resolved URLs are masked in logs with `::add-mask::` to reduce accidental exposure.
- Masking does not prevent the URL from being written to files or artifacts. Treat artifacts containing resolved URLs as sensitive.
- Avoid printing secrets or signed URLs in pull request workflows triggered by forks.
- Use least-privilege permissions in your workflow:

```yaml
permissions:
  contents: read
```

## Repository structure

```text
.
├── .github/
│   ├── actions/
│   │   └── streamlink-url/
│   │       └── action.yml
│   └── workflows/
│       └── test.yml
├── README.md
└── LICENSE
```

## Development

To test the action locally, you can use [act](https://github.com/nektos/act):

```bash
act workflow_dispatch \
  -W .github/workflows/test.yml \
  --input stream-url=https://www.twitch.tv/somechannel
```

Before publishing a release:

1. Update the version in the README examples if needed.
2. Run the test workflow against at least one supported service.
3. Create a Git tag such as `v1.0.0`.
4. Move the major version tag if you follow semantic versioning:

```bash
git tag -fa v1 -m "Update v1 tag"
git push origin v1 --force
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Disclaimer

This project is not affiliated with or endorsed by Streamlink or any streaming service. Users are responsible for complying with applicable terms of service and copyright laws.
