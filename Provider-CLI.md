[VEIL](https://github.com/SaintNick1214/veil/wiki)  /  **Destinations**  /  6.1.0

## Prepare a Grid carrier before using a service

This is the owner-side source workflow for [Cloudflare Stream](https://github.com/SaintNick1214/veil/wiki/Cloudflare-Stream), [Mux](https://github.com/SaintNick1214/veil/wiki/Mux) and [PeerTube](https://github.com/SaintNick1214/veil/wiki/PeerTube). If a host stores bytes unchanged, choose [S3 and RustFS](https://github.com/SaintNick1214/veil/wiki/S3) or [Local storage](https://github.com/SaintNick1214/veil/wiki/Local-storage). Grid adds a video carrier so encrypted bytes can travel through a video pipeline.

### Offline first

Start in the [release checkout](https://github.com/SaintNick1214/veil/wiki/CLI) with the virtual environment active. Use Python 3.12, a C++17 compiler, FFmpeg with libx264 and ffprobe. Install the **provider dependencies** in addition to the base CLI. The build and local test need no service credentials.

```sh
python -m pip install -r deploy/core.txt -r deploy/providers.txt -r destinations/requirements.txt
python grid/build.py
python -m destinations --help
umask 077
job="$(mktemp -d "$HOME/odrm-grid.XXXXXXXX")"
python -m destinations grid static/orbit.mp4 --proof "$job/owner.odrg" --out "$job/carrier.mp4"
python -m destinations check "$job/carrier.mp4" --proof "$job/owner.odrg" --out "$job/local.mp4"
cmp static/orbit.mp4 "$job/local.mp4"
```

The final comparison should be silent and exit successfully. **Keep `owner.odrg` private.** It includes a decryption key, lengths and digests. The only media sent to a video service is the carrier.

### Publish once

Select one destination in Admin, test the settings and export an encrypted profile to the owner’s private directory. Set `profile` to that file’s path. The terminal prompts for its passphrase. [Cloudflare Stream](https://github.com/SaintNick1214/veil/wiki/Cloudflare-Stream) and [Mux](https://github.com/SaintNick1214/veil/wiki/Mux) also describe environment bindings. For an unattended configuration see the [private operator fields](https://github.com/SaintNick1214/veil/blob/v6.1.0/docs/providers.md#private-operator-settings). On POSIX, plaintext JSON settings require mode 0600.

> **Remote write** · The following command creates one private upload. Check authorization, available minutes, service policies and costs first. Use a new job directory for each new upload.

```sh
profile="$HOME/private/provider.odrmprofile"
python -m destinations publish "$job/carrier.mp4" --proof "$job/owner.odrg" \
  --settings "$profile" --receipt "$job/job.odrmreceipt" --confirm-private-upload
```

For a Cloudflare backup, use the actual `.odrmstream` path. Keep each receipt with its matching proof. The receipt binds the job to its provider, carrier and account, token ID or instance. It cannot decrypt the film.

### Recover and check

Wait for processing. **This step reads the remote rendition** and can incur delivery costs. It uses the existing receipt and writes a new output.

```sh
python -m destinations recover --settings "$profile" --proof "$job/owner.odrg" \
  --receipt "$job/job.odrmreceipt" --out "$job/returned.mp4"
cmp static/orbit.mp4 "$job/returned.mp4"
```

If the asset is still processing, retry **recover** only. After an uncertain upload response, inspect the original reservation before starting another. A lost proof or an unverified rendition prevents a valid restore. Never discard the original based on an upload confirmation.

### Optional delivery outputs

- Add `--grant-out "$job/carrier.link"` to recovery for a private temporary URL to the encrypted carrier. It contains no movie key.
- For Cloudflare or Mux only, add `--watch https://watch.example.org --watch-link "$job/movie.link" --include-key` to generate a complete Watch link using your trusted site. Mux needs the opt-in module. Use new output names for another run.
- Check [Compatibility](https://github.com/SaintNick1214/veil/wiki/Compatibility) and the [delivery evidence](https://github.com/SaintNick1214/veil/blob/v6.1.0/docs/live-providers.md) before selecting a rendition. The provider can change its encoder at any time.

---

[← PeerTube](https://github.com/SaintNick1214/veil/wiki/PeerTube)  ·  [All guides](https://github.com/SaintNick1214/veil/wiki)
