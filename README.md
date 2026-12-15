# Unlicensed Mattermost server build

This repository is a fork of [mattermost/mattermost](https://github.com/mattermost/mattermost). It builds the
open source Mattermost server with one change: the 200/250 active-user limits that an unlicensed server applies
are set to zero, so an unlicensed server has no user cap. Nothing else differs from upstream.

This is an unofficial build. Mattermost is a trademark of Mattermost, Inc.; this project is not affiliated with
or endorsed by Mattermost, Inc.

## Branches

- `main` (default): this README and the build workflows. No server source.
- `kbmh/v<version>`: upstream's release tag `v<version>` plus exactly one commit, the patch. The patch changes
  the two limit constants in `server/channels/app/limits.go` and the tests that assert them, and adds a test
  that an unlicensed server creates a 251st active user.
- `master` and the other upstream branches are upstream's, untouched.

## Building an image

The **Build image** workflow (`workflow_dispatch`, input `version`, e.g. `12.0.1`) builds `kbmh/v<version>`:

1. It checks that the branch is upstream's `v<version>` tag plus exactly one commit.
2. It runs the user-limit tests against PostgreSQL.
3. It builds the server for linux/amd64 and the web app, with build number `<version>-kbmh.<run number>`.
   The build number is never `dev`: a `dev` build compiles in the source-available code under
   `server/enterprise/`, which this build leaves out. The workflow fails if the binary carries the
   `sourceavailable` or `enterprise` build tag.
4. It packages the server with upstream's `make package-linux-amd64` and builds upstream's
   `server/build/Dockerfile` from that package.
5. It pushes `ghcr.io/palmatech-ltd/mattermost:<version>-kbmh.<run number>` and moves
   `ghcr.io/palmatech-ltd/mattermost:<version>-kbmh` to it.

From the GitHub CLI:

```bash
gh workflow run build-image.yml -R PalmaTech-LTD/mattermost -f version=12.0.1
```

## Moving to a new upstream release

```bash
git remote add upstream https://github.com/mattermost/mattermost.git   # once per clone
git fetch upstream --no-tags "refs/tags/v<new>:refs/tags/v<new>"
git switch -c kbmh/v<new> v<new>
git cherry-pick <the patch commit of the previous kbmh/v* branch>
cd server && go test ./channels/app ./channels/api4 -run '<the limit tests>'   # or let the workflow run them
git push origin kbmh/v<new>
gh workflow run build-image.yml -R PalmaTech-LTD/mattermost -f version=<new>
```

## Running an image locally

```bash
docker network create mm
docker run -d --name mm-db --network mm -e POSTGRES_USER=mmuser -e POSTGRES_PASSWORD=mmpass \
  -e POSTGRES_DB=mattermost postgres:15
docker run -d --name mm --network mm -p 8065:8065 \
  -e MM_SQLSETTINGS_DRIVERNAME=postgres \
  -e MM_SQLSETTINGS_DATASOURCE='postgres://mmuser:mmpass@mm-db:5432/mattermost?sslmode=disable' \
  ghcr.io/palmatech-ltd/mattermost:12.0.1-kbmh
curl -s localhost:8065/api/v4/system/ping
```

## License

The source in this repository is licensed as upstream's [`LICENSE.txt`](https://github.com/mattermost/mattermost/blob/master/LICENSE.txt)
describes: the server under the GNU Affero General Public License v3, with the exceptions listed there. Our patch
is offered under the same terms. Under AGPL v3 §13, this repository is where the source of the server we run is
published.
