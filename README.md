# Trip Planner

Password-protected trip pages for GitHub Pages. Each trip has its own folder, so the repo can hold more than one.

## Structure

```
TripPlanner/
├── index.html                      # Neutral landing page (no trip list)
├── README.md
└── <trip-slug>/
    ├── index.html                  # Login page for the trip
    └── <sha1-of-password>/
        └── index.html              # The trip page itself
```

Example: `family-trip-2027/` is published at `https://<user>.github.io/TripPlanner/family-trip-2027/`.

## How the password works

The login page hashes what you type with SHA-1 and tries to open `<hash>/index.html`. If the folder exists, you are in.
This keeps casual visitors out, but it is not real security. Anyone who can read the repo can see the folder name.
So the trip pages here must never contain private information (home address, hotel details, confirmation numbers, budget, children's details).

## Add a new trip

1. Copy an existing trip folder to `<new-slug>/` and delete its hash folder.
2. Pick a password and get its SHA-1:
   ```powershell
   $password = "yourpassword"
   $sha1 = [System.Security.Cryptography.SHA1]::Create()
   -join ($sha1.ComputeHash([System.Text.Encoding]::UTF8.GetBytes($password)) | ForEach-Object { $_.ToString("x2") })
   ```
3. Create the folder `<new-slug>/<hash>/` and put the trip's `index.html` in it.
4. Edit the title and dates on `<new-slug>/index.html`.
5. Commit and push. GitHub Pages republishes in about a minute.

## Change a trip's password

Rename the hash folder to the SHA-1 of the new password, then commit and push.

## Archive

`2026DCTrip/` holds the files from the 2026 Washington, D.C. class trip, kept for history. It is listed under `exclude` in `_config.yml`, so GitHub Pages does not publish it. The files are still readable in the repo itself.