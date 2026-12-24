# 🏛️ Washington D.C. Trip 2026 — Itinerary

Password-protected itinerary for the 8th grade class trip to Washington, D.C.

## Features

- **Password protected** using [protected-github-pages](https://github.com/chrissy-dev/protected-github-pages)
- **3-day tabbed itinerary** (Wednesday Apr 29, Thursday Apr 30, Friday May 1)
- **Auto-highlights** the current event based on Eastern Time
- **Auto-refreshes** every 30 minutes
- **Auto-selects** the correct day tab
- **Mobile-friendly** responsive design

## Password

The default password is: `dctrip2026`

### To change the password:

1. Pick a new password
2. Generate its SHA1 hash (use an online tool or run):
   ```powershell
   $password = "yournewpassword"
   $sha1 = New-Object System.Security.Cryptography.SHA1Managed
   $bytes = [System.Text.Encoding]::UTF8.GetBytes($password)
   $hash = $sha1.ComputeHash($bytes)
   ($hash | ForEach-Object { $_.ToString("x2") }) -join ''
   ```
3. Rename the hash folder to the new hash value
4. Commit and push

## Deploy to GitHub Pages

1. Create a new GitHub repository
2. Push this folder's contents to the `main` branch
3. Go to **Settings → Pages → Source** and select `main` branch
4. Your site will be live at `https://<username>.github.io/<repo-name>/`

## Project Structure

```
DCTrip/
├── index.html                                    # Login/password page (root)
├── README.md
└── f07d2298d272132e3b689094b2db00449ee45c80/     # SHA1("dctrip2026")
    └── index.html                                # The actual itinerary
```
