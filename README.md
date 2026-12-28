# ClientFlow

![Desktop preview](screenshots/desktop.png)

[View mobile preview](screenshots/mobile.png)

A lightweight freelance workspace for tracking leads, projects, and payments. Built as a responsive, browser-based product demo with no build tools or paid APIs required.

## Live demo

After enabling GitHub Pages, the project will be available at `https://YOUR-USERNAME.github.io/clientflow/`.

## Features

- **Overview dashboard** with revenue, active projects, open leads, and outstanding payments.
- **Lead pipeline** with stages, search, estimated value, notes, and edit/delete actions.
- **Project tracker** with client, value, status, service, and due date.
- **Payment tracker** for paid and pending amounts.
- **Local persistence** using the browser's `localStorage`.
- Responsive layout, accessible labels, keyboard-friendly dialogs, and reduced-motion support.

## Run locally

No installation is required. Open `index.html` in a browser, or use the VS Code Live Server extension.

## Tech stack

- HTML5
- CSS3 (responsive layout and custom components)
- Vanilla JavaScript
- Browser `localStorage`

## Privacy and limitations

All entries are stored locally in the current browser on the current device. There is no account system, cloud sync, server, or real email/payment integration. Clearing browser site data will remove saved entries. Do not use this demo to store sensitive client information.

## Project structure

```text
clientflow/
├── index.html
├── styles.css
├── app.js
├── README.md
├── TESTING.md
├── LICENSE
└── .gitignore
```

## Roadmap

- Export and import workspace data as JSON/CSV.
- Add project milestones and task checklists.
- Add optional backend authentication and cloud sync.
- Add invoice PDF generation and email reminders.

## License

MIT. See [LICENSE](LICENSE).
