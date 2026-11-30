# Recommended feeds

The news feeds and government release pages that Invisible College suggests for each research area. The app
checks this folder once a day, so a new feed or a new government page reaches every install without an app release.

| File | Research area |
|---|---|
| `invisible-college.json` | UAP |
| `cryptozoology.json` | Cryptozoology (empty for now) |

Each list has a signature beside it (`<area>.json.sig`). The app only uses a list whose signature checks out
against the release keys built into it. If the check fails, the app keeps the list it had and says so on
News → Sources.

## Suggesting a feed

Open a pull request that edits the area's `.json` file:

- add the feed to `feeds` (`title`, `url`, `every_minutes`, `folder`), or a page that publishes official files to
  `watches` (`name`, `url`, `collection`, `every_hours`, and `match` to limit the file types);
- raise `version` by one and set `updated` to today's date;
- say in the pull request why the source is worth following.

Only public sources go in. A feed's `title` and a watch's `name` identify the entry from one version to the next,
so keep them unchanged when only the address changes.

Your pull request does not need a signature. After merging, a maintainer re-signs the list:

```
dixie feedpack sign feeds/invisible-college.json --key /path/to/release.key
```

and commits the new `.sig`. Until then, the app reports a failed signature check and keeps the previous list.

## How the app applies a new version

- Areas that took the recommended feeds get the new entries automatically.
- Feeds and watches someone removed stay removed.
- Entries dropped from the list are not removed from anyone's subscriptions. The app marks them "no longer in the
  recommended list".
- A changed address is applied only where the person has not edited that entry.
