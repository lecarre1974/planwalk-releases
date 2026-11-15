# Plan Walk

**Walk the building from the drawings.** Plan Walk is a web app for construction drawings and site photos that
runs on your own Linux server. Teams import the drawing sheets, drop numbered pins where 360° and still photos were
taken, and record what they found at each spot. Anyone on the project can then open a sheet, click a pin and look
around the room from their desk, while others work on the same project and see each other's changes live.

It runs entirely on your network with its own logins, makes no outbound connections, and works in Chrome and
Firefox on Windows desktops, including VMware Horizon virtual desktops without a graphics card.

**[Watch the one-minute overview video](video/PlanWalk-overview.mp4)** (1080p, about 42 MB), or the
[smaller 720p copy](video/PlanWalk-overview-small.mp4) (about 15 MB). It has captions and no sound.

![A floor plan with numbered pins and the list of locations](images/finding-your-way-around-a-plan.webp)

## What it does

- **Projects, buildings and floors.** Each project holds its buildings, their floors and the drawing sheets for
  each floor, with client, site, contacts, dates and status. People see only the projects they're on.
- **Import drawings from PDF.** A multi-page drawing set comes in at once: Plan Walk reads each page's sheet number,
  title and floor and suggests the discipline; someone checks the list and adds them. Sheets zoom smoothly however
  large they are, and can be replaced with a new revision without moving the pins.
- **Pins for locations, assets and findings.** A pin belongs to the floor, so it shows on every discipline's sheet
  of that floor. Each has a room, grid reference, tags, notes and custom details such as serial number or make and
  model. Findings also carry a status, priority, owner and due date.
- **360s, photos and video.** 360° photos, stills and video clips (regular and 360°). The 360 viewer shows a small
  plan with the way you're facing and arrows to walk to the next room. **Compare visits** puts two capture dates
  side by side, turning together. Location data from phones and cameras is removed from every upload.
- **Directions and measuring.** Plan north per floor, the direction each photo faced, and distances on any sheet
  once its scale is set.
- **Working together.** Live cursors and initials show who is where; text merges as people type; comments on every
  pin; undo for your own changes.
- **Reports and exports.** A PDF report of a project or a sheet, with every pin, its details, comments and photos.
  A whole project exports as one zip that another Plan Walk server can import.
- **Accounts and roles.** Site administrators add and remove accounts and see storage and backups on the Admin
  page; each project has its own team of viewers, editors and project admins.

| | |
|---|---|
| ![Projects page](images/projects.webp) | ![A location's details, its 360 and photos](images/locations-assets-and-findings.webp) |
| **Projects:** search, status, open findings | **A location:** details, tags, notes, 360s and photos |
| ![The 360 viewer](images/viewing-360s-and-comparing-visits.webp) | ![Importing a drawing set](images/adding-drawings-sheets.webp) |
| **360 viewer:** the plan inset shows the way you face | **PDF import:** sheet number, title and floor read from each page |

![Two people on the same sheet](images/working-with-others.webp)

## Download and install

Each version is under **[Releases](../../releases)** as one file, `PlanWalk-<version>-linux-x64.tar.gz` (about
215 MB). It is the complete offline installer: its own Node.js runtime, the app, the install script, the nginx and
Apache settings, and the documentation. Nothing is downloaded during installation.

**Server:** Ubuntu 24.04 LTS or Debian 13, x86_64, with systemd; 4 GB RAM and 2 cores. No internet connection
needed. **In front:** your nginx or Apache with your HTTPS certificate, serving Plan Walk under a path such as
`/apps/planwalk/`.

1. On a computer with internet access, download the `.tar.gz` from the release and check it against the SHA-256
   in the release notes (`sha256sum PlanWalk-<version>-linux-x64.tar.gz`).
2. Copy it to the server, unpack it and run the installer:

   ```sh
   tar xzf PlanWalk-1.0.0-linux-x64.tar.gz
   cd PlanWalk-1.0.0-linux-x64
   sudo ./install.sh --base-path /apps/planwalk
   ```

3. Follow **`README.md` inside the download** from section 5: the nginx or Apache settings for the dashboard path,
   creating the first administrator (`sudo planwalk create-admin`), and the checks that it works. It also covers
   backups, upgrades, moving storage to a network mount, and troubleshooting.

**Upgrading** is the same: unpack the newer release and run its `install.sh`. Settings and data are kept, a backup
is taken first, and `sudo planwalk rollback` returns to the previous version.

## Licence

Plan Walk is proprietary software of Polk & Zane LLC, used only under a signed licence agreement (see
[LICENSE](LICENSE)). Its open-source components and their licences are listed in each release.
