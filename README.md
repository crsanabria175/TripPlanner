# Trip Planner

Trip pages for GitHub Pages, behind one password. Open the site, enter the password, and pick a trip from the home page.

## Structure

```
TripPlanner/
├── index.html                     # Login page
├── README.md
└── <sha1-of-password>/            # Everything behind the password
    ├── index.html                 # Home page that links to each trip
    ├── 2027FamilyTrip/index.html
    ├── 2026DCTrip/index.html
    ├── 2026SmokyMountainsTrip/index.html
    ├── 2024NYCTrip/index.html
    ├── 2024BahamasCruise/index.html
    ├── 2023PhiladelphiaTrip/index.html
    ├── 2022NewPaltzTrip/index.html
    ├── 2022BostonAquariumTrip/index.html
    └── 2021DCTrip/index.html
```

## How the password works

The login page hashes what you type with SHA-1 and tries to open `<hash>/index.html`. If that folder exists, you are in.
This keeps casual visitors out, but it is not real security. The repo is public, so anyone can read the folder name and every file in it.
Do not put private information in a trip page: no home address, no private home or rental addresses, no confirmation numbers, no budget, and no details about children.

## The home page

The upcoming trip is a card at the top. Past trips can be shown as a timeline or as pins on a map, and the page remembers which one you picked. Both views read the same two lists (`PAST` and `PLACES`) near the top of the script in `<hash>/index.html`.

## Add a trip

1. Create `<hash>/<year><Name>Trip/index.html`.
2. Add the trip to `PAST` in `<hash>/index.html` (and its city to `PLACES` if the map does not have it yet).
3. Add a "← All trips" link that points to `../` so people can get back to the home page.
4. Commit and push. GitHub Pages republishes in about a minute.

## Change the password

Get the SHA-1 of the new password:

```powershell
$password = "yournewpassword"
$sha1 = [System.Security.Cryptography.SHA1]::Create()
-join ($sha1.ComputeHash([System.Text.Encoding]::UTF8.GetBytes($password)) | ForEach-Object { $_.ToString("x2") })
```

Rename the `<hash>` folder to that value, commit, and push.