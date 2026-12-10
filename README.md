# TicketBoard (GitHub Pages edition)

A static ticket / task manager. The page is hosted on GitHub Pages and stores all data in a GitHub repository:

| TicketBoard | GitHub |
|---|---|
| Ticket | Issue (labels `status:*`, `type:*`, `priority:*`) |
| Sprint | Milestone |
| Comment | Issue comment |
| Logged time | Issue comment with a hidden marker |
| Estimate, due date | Hidden comment at the end of the issue text |

Because the data is in GitHub Issues, everything also works in GitHub itself, and everyone with access sees the same tickets.

## Deploy

1. Create a new repository (e.g. `ticketboard`) and upload these files (`index.html`, `.github/`, `README.md`).
2. Repo → **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Push to `main`. After about a minute the app is live at `https://<user-or-org>.github.io/<repo>/`.

> GitHub Pages from a **private** repo needs a paid plan, and the published site is public anyway.
> The page itself contains no data, so the simplest setup is: **public repo for the app** and a **separate private repo for the tickets**.

## Connect

1. Create a **tickets repository** (can be private) and invite your teammates as collaborators.
2. Each person creates a [fine-grained token](https://github.com/settings/personal-access-tokens/new):
   *Only select repositories* → the tickets repo, permission **Issues: Read and write**.
3. Open the TicketBoard page, enter `owner/tickets-repo` and the token, click **Connect**.
4. Optional: **Team → Create standard labels**.

The token stays in the browser's localStorage and is only sent to api.github.com.

## Notes

- The board refreshes every 30 seconds and when you click **Refresh**.
- Tickets can't be deleted from the app (GitHub doesn't allow deleting issues via the API); close them or delete them on GitHub.
- Estimates, due dates and time logs are stored in hidden HTML comments, so don't remove those when editing issues on GitHub.
- Pull requests are ignored; only issues are shown.
