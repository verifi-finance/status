# Verifi Status

This repository runs the public status page for Verifi: https://status.verifi.finance

It uses [Upptime](https://upptime.js.org). GitHub Actions checks each service, GitHub Issues hold the incidents, and GitHub Pages serves the page.

## Current status

<!--start: status pages-->
<!--end: status pages-->

Upptime writes the table above. Do not edit it by hand.

## How it works

- Checks are scheduled every 5 minutes on GitHub Actions. GitHub can start a scheduled run late.
- When a service is down, Upptime opens a GitHub issue and the incident shows on the status page.
- When the service recovers, Upptime comments on the issue and closes it.
- Upptime deletes an incident that lasted less than 15 minutes if nobody commented on it.

## Post an incident update

Comment on the open issue for the incident. The comment shows on the status page. You need write access, because Upptime locks incident issues.

Everything in this repository is public. Do not post customer data or internal details.

## Announce planned maintenance

1. Open a new issue with the "Maintenance Event" template.
2. Set `start` and `end` in the comment block at the top. Use ISO 8601 times with a time zone.
3. In `expectedDown`, list the services that will be down: `web-app`, `realtime-api`, `website`. Upptime does not open an incident for them during the window.
4. Add the `maintenance` label. The event shows on the status page only with this label. Create the label if it does not exist yet.

Upptime closes the issue after the end time.

## Add an endpoint

1. Add a `name` and `url` under `sites` in [`.upptimerc.yml`](./.upptimerc.yml). Use public production endpoints only.
2. Open a pull request to `master`.

After the merge, the "Setup CI" workflow checks the new endpoint and rebuilds the page. See the [configuration docs](https://upptime.js.org/docs/configuration) for all options.

Do not edit the files in `.github/workflows`. Upptime generates them from `.upptimerc.yml`.

## License

- Code: [MIT](./LICENSE)
- Data in the `history` directory: [Open Database License](./history/LICENSE)
