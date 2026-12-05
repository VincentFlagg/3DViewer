Every version is listed on the [Releases](https://github.com/VincentFlagg/3DViewer/releases) page with what changed, and in the [CHANGELOG](https://github.com/VincentFlagg/3DViewer/blob/main/CHANGELOG.md).

## Know when there is an update

**Admin → Support & ideas → Version and updates** shows:

- **This server runs**: the version of your image, for example `4.5.1`, or `4.5.1+2 (abc1234)` for a `:latest` build made 2 changes after release 4.5.1;
- **Newest release**: the newest version on the [Releases](https://github.com/VincentFlagg/3DViewer/releases) page and its date, with **What's new** (its release notes) and **How to update** (this page);
- **Check now**, to ask at once;
- who sees the version at the bottom of the main page's sidebar: the admin, signed-in accounts and visitors (people not signed in or on a share link) each have a tick box. By default the admin and accounts see it.

Once a day the server asks GitHub for the newest release. It's one anonymous request for public information; nothing about your server or your models is sent. Untick **Check for updates** to stop it, or set `DISABLE_UPDATE_CHECK=true` in the Compose file to turn it off for good.

When a newer release is out:

- the admin sees a small **↑ Update available** tab under the top bar, on the main page and the Admin page; it opens **Support & ideas**;
- a [notification](Notifications) is sent once for that version, if notifications are set up.

Only published releases count. `:latest` is also rebuilt between releases (security updates, dependency updates, fixes). Those builds don't show the tab or send a notification; the next release does.

Images from before this feature only know themselves as `latest (abc1234)`, so they can't tell whether they're behind. Pull the image once more to get a version number.

## Update

- **Dockhand, Container Manager or Container Station**: pull the new image and redeploy the project.
- **Command line**: `docker compose pull && docker compose up -d`.

Then hard-refresh the browser: **Ctrl+Shift+R**, or **Cmd+Shift+R** on a Mac.

Your libraries, settings, accounts, notes and thumbnails are kept: they are in the data folder and next to your models.

## Stay on one version

`:latest` always has the newest version. To stay on one version, use its number instead:

```yaml
    image: ghcr.io/vincentflagg/3dviewer:1.0.0
```

## Security updates

The image is rebuilt every week, so security fixes for the operating system, Node and Chromium reach `:latest` even when 3D Viewer itself doesn't change. Pull it now and then even when there is no new release.

## Before a big update

Download a settings backup (**Admin → Backup**) first. See [Backups](Backups).
