# Login setup

Each person gets their own access code. They enter it on the site once, and that browser stays logged in.

## First-time setup

1. **Upload the files** from `Blue_Tape_Terminal_GitHub_Pages.zip` to your GitHub repository. Include the hidden `.github` folder. Delete `data/access_registry.json` if it is there.
2. **Add your codes.** Go to **Settings > Secrets and variables > Actions > New repository secret**.
   - Name: `ACCESS_CODES`
   - Secret: everything in `PRIVATE_ACCESS_CODES.txt`
3. **Let the workflow publish the site.** Go to **Settings > Pages** and set **Source** to **GitHub Actions**.
4. **Run it.** Go to **Actions > Update Live YFinance Terminal Data > Run workflow**. When it shows a green tick, open your site and enter your code.

Steps 2 and 3 must be done before step 4. A run started by the upload in step 1 may fail with a red cross. That is expected.

## Add or remove someone

1. Open `access-code-generator.html` on your computer and paste in your current list.
2. Type a name to add someone, or delete a line to remove someone.
3. Copy the full list and save it in your own private copy.
4. On GitHub, edit the `ACCESS_CODES` secret and paste the full list.
5. Run the workflow again (step 4 above).
6. Send the new person their code privately.

GitHub never shows a saved secret again, so always keep your own copy. A password manager is a good place.

Someone who is removed is logged out soon after the update is published. They cannot open any data published after that.

## Good to know

- **Never upload** `PRIVATE_ACCESS_CODES.txt` or `data/universe_cache.json`.
- A code can be shared. Giving each person their own lets you remove one without affecting the others.
- **Lock Screen** forgets the code in that browser. The same code opens it again.
- The workflow also runs on weekdays at 15:00 and 21:30 UTC, and whenever you change files in the repository.
- GitHub pauses scheduled workflows in public repositories after 60 days without activity. If that happens, re-enable the workflow in the **Actions** tab.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| "ACCESS_CODES is missing or empty" | Add the secret (step 2). |
| "code is too short" or "write it as Name: CODE" | Fix that line in your list, then update the secret. |
| "No market data was downloaded" | Yahoo Finance did not respond. The published site is unchanged. Run the workflow again later. |
| The publish step fails | Set the Pages source to **GitHub Actions** (step 3). |
| "That access code is not valid" for a new code | Run the workflow after changing the secret, then refresh the site. |

## What is still public

- **Scoring code:** if the repository is public, so are the Python files that calculate the scores.
- **Old data:** earlier versions in the repository history can still be read. A fresh repository avoids this.

## Building on your own computer

Run `pip install cryptography` and set the `ACCESS_CODES` environment variable before running `build_live_terminal_html.py`.
