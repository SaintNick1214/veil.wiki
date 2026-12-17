[VEIL](https://github.com/SaintNick1214/veil/wiki)  /  **Start here**  /  6.1.0

## Manage one owner session

Open **Admin** from the desktop toolbar. **Back to comparison** returns to the same tab, movie and preparation. Admin shares its session with other tabs on the owner computer. Keep the owner service on loopback. A recipient needs only the [player](https://github.com/SaintNick1214/veil/wiki/Watch).

![Admin overview in a clean session with Local storage verified and other destinations unconfigured](https://raw.githubusercontent.com/wiki/SaintNick1214/veil/images/admin.png)

| Area | What to do there |
| --- | --- |
| Overview | See the default destination, active connections and recent activity. **Refresh** reads local state without contacting providers. |
| Destinations | Choose one profile, test its settings and save it for the session. |
| Integrations | Validate local queue paths, tags and categories. Optionally check service identity or availability. |
| Jobs | Inspect comparisons and local queue status. See [Jobs and recovery](https://github.com/SaintNick1214/veil/wiki/Jobs). |
| Setup | Review commands for the separately installed CLI or export a worker configuration. Copying a command runs nothing. |

### Test and save a destination

[Cloudflare R2](https://github.com/SaintNick1214/veil/wiki/R2) uses a dedicated CLI in this checkout. The generic S3 form requires bucket ACL and policy APIs that R2 omits.

1. Open **Destinations** and select [Local storage](https://github.com/SaintNick1214/veil/wiki/Local-storage), [Cloudflare Stream](https://github.com/SaintNick1214/veil/wiki/Cloudflare-Stream), [S3 compatible](https://github.com/SaintNick1214/veil/wiki/S3), [Mux](https://github.com/SaintNick1214/veil/wiki/Mux) or experimental [PeerTube](https://github.com/SaintNick1214/veil/wiki/PeerTube). For an origin use scheme and host with an optional port. Omit paths, credentials, queries and fragments. Use HTTPS outside loopback.
2. **Test settings** checks the form without replacing the active session. **Check connection** rechecks the active profile. These checks use the selected service only. They create no video, object or job.
3. Save to use the settings now. For persistence, enable **Save an encrypted copy in this browser** and use a unique passphrase of at least 12 characters. Export a backup before changing browser profiles or computers.
4. For a library, open **Integrations → Local queue** first. In **Setup** download `queue.json` and deliver it privately to the worker host. The file contains paths and rules. URLs and service credentials stay out of it. Install [submission clients](https://github.com/SaintNick1214/veil/wiki/Hook-setup) separately.

### Read a status

| Status | Meaning and next step |
| --- | --- |
| Not configured | No active profile. Unused optional providers can stay this way. |
| Configured | Session settings exist. Run the connection check. |
| Rule checked | A synthetic event passed local validation. Register the real hook separately. |
| Verified | The selected read-only check passed. Verify a real restore separately before depending on the destination. |
| Saved · Locked | Unlock the encrypted copy in this browser to reconnect. |
| Needs attention | Read the next step, fix that profile and recheck. A failed replacement preserves the previous session. |

### Know what the default changes

**Set as default** remembers a destination type in this browser and selects it for new **Setup** instructions. **Upload to Stream** still goes to Cloudflare. Explicit CLI settings control each invocation. Queued and retried imports use the worker’s configured local store. Changing the browser default never rewrites that file. For a new queue destination, [drain and separate the queues](https://github.com/SaintNick1214/veil/wiki/Jobs#change-storage).

**Clear session** keeps the encrypted backup. **Forget copy** removes this browser’s backup only. Use the provider to revoke a credential. See [Security and backups](https://github.com/SaintNick1214/veil/wiki/Security) and the [connection checks by service](https://github.com/SaintNick1214/veil/blob/v6.1.0/docs/admin.md#connect-a-destination).

---

[← First movie](https://github.com/SaintNick1214/veil/wiki/First-movie)  ·  [All guides](https://github.com/SaintNick1214/veil/wiki)  ·  [Quality and size →](https://github.com/SaintNick1214/veil/wiki/Quality-and-size)
