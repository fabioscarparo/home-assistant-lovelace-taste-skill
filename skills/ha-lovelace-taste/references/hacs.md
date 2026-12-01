# Publishing in the HACS default store

Contents:
1. Before the submission: repository, `hacs.json`, validation, README, brand icon
2. The pull request to `hacs/default`
3. What the review looks at
4. After the merge

What follows comes from real submissions, reviewed in November 2026: card repositories (HACS
category `plugin`) and integrations that serve their own cards (category `integration`). The
process and the checks change over time: read the publishing guide at
`https://hacs.xyz/docs/publish/start` again before submitting.

## 1. Before the submission

### The repository

- Public, not archived, with a description, topics and issues turned on. The HACS action checks
  these together with the README and `hacs.json`.
- A license that is yours to give. A fork of a repository with no license is not: all rights
  stay with the upstream author, and publishing their code under MIT with only your name in
  `LICENSE` gets the submission refused. Either the upstream author adds an open source license
  (then keep their copyright line next to yours), or you get their written agreement to the
  relicensing and link it in the pull request.

### `hacs.json`

At the root of the repository:

```json
{
  "name": "My Device Cards",
  "filename": "my-device-cards.js",
  "homeassistant": "2025.3.0"
}
```

- Plugin: `name`, `filename` (the file HACS adds as a dashboard resource, at the root or in
  `dist/`) and `homeassistant`, the oldest version the card supports.
- Integration: `name` and `homeassistant`, plus `country` (for example `"IT"`) when it only
  works in one country.
- No `render_readme`: HACS 2 no longer reads it and always shows the README.

### Validation actions

`.github/workflows/validate.yml`:

```yaml
name: Validate

on:
  push:
  pull_request:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

permissions: {}

jobs:
  hacs:
    runs-on: ubuntu-latest
    steps:
      - uses: hacs/action@main
        with:
          category: plugin # or integration

  hassfest: # integrations only
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.1
        with:
          persist-credentials: false
      - uses: home-assistant/actions/hassfest@master
```

Both must pass with no `ignore` key: a check that is turned off doesn't count. Publish a release
after they pass; the pull request links to that release and to the passing runs.

### The README as HACS shows it

- HACS shows the README inside Home Assistant, where relative image paths don't resolve. Use
  absolute URLs for every image (`https://raw.githubusercontent.com/<owner>/<repo>/main/...`),
  both sources of a light and dark `<picture>` included.
- Add the My Home Assistant button that opens the repository in HACS:

  ```markdown
  [![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=OWNER&repository=REPO&category=plugin)
  ```

  Use `category=integration` for an integration. An integration can add the button that starts
  its setup too: `https://my.home-assistant.io/redirect/config_flow_start/?domain=<domain>`.

### Brand icon of an integration

From Home Assistant 2026.3 an integration ships its own icon in
`custom_components/<domain>/brand/`: `icon.png` at 256×256 px and `icon@2x.png` at 512×512 px.
Home Assistant serves them at `/api/brands/integration/<domain>/icon.png`. A test that fetches
both and checks the PNG size keeps them from breaking:

```python
@pytest.mark.parametrize(("image", "size"), [("icon.png", 256), ("icon@2x.png", 512)])
async def test_brand_icon(hass, hass_client, image, size):
    await setup_integration(hass)
    assert await async_setup_component(hass, "brands", {})
    resp = await (await hass_client()).get(f"/api/brands/integration/{DOMAIN}/{image}")
    assert resp.status == 200 and resp.content_type == "image/png"
    body = await resp.read()
    assert int.from_bytes(body[16:20], "big") == size and int.from_bytes(body[20:24], "big") == size
```

## 2. The pull request to `hacs/default`

- Fork `hacs/default`, add `owner/repo` to the `plugin` or `integration` file, and open the pull
  request with the template filled in: every box of the checklist, the link to the current
  release, the link to the passing HACS action run and, for an integration, the hassfest run.
- Then wait. Pull requests are reviewed oldest first. Don't request reviews, don't comment,
  don't open a second pull request, don't ask others to comment, and don't merge the default
  branch unless a maintainer asks: any of these delays the review or gets the pull request
  closed. The repository can keep changing while it waits; the reviewer looks at it as it is
  then.
- Changes requested: fix them, publish a new release with the actions passing, then re-request
  review. A short reply with the release and the passing run helps. A pull request marked as
  draft is out of the queue until it is marked ready again.
- After the merge it can take up to 8 hours before the repository shows up in HACS.

## 3. What the review looks at

The reviewer reads the code, with file names and line numbers. These came up in real reviews;
the same rules hold for any card and any integration that serves one.

- **Escape every value that goes into markup, attributes included.** A card that builds HTML
  strings escaped its labels but wrote `icon="${config.icon}"` and `stateObj.attributes.icon` as
  they were: a quote in either breaks out of the attribute and injects markup into the
  dashboard. Escape icons, entity ids, option keys, colors and every other value from config,
  states or attributes, or set them as properties on the element instead of writing them into a
  string (see `card-api.md`, section 3).
- **No blocking I/O on the event loop.** Reading a font file in an entity constructor, calling
  `Path.is_file()` or `open()`, or building a `ZoneInfo` on every poll (it reads the time zone
  database from disk the first time) all block every other integration while they run, and
  Home Assistant logs them. Do the work once in the executor
  (`await hass.async_add_executor_job(...)`), resolve time zones at module level or with
  `await dt_util.async_get_time_zone(...)`, and pass the results in.
- **Admin-only actions** for anything that changes Home Assistant's configuration (the Energy
  dashboard preferences, for example) or writes files: register them with
  `async_register_admin_service` from `homeassistant.helpers.service`, and check every target
  path with `hass.config.is_allowed_path`.
- **Nothing private under `/config/www`.** Everything there is served at `/local/` without
  authentication: a bill saved there can be downloaded by anyone who reaches the instance and
  guesses its name. Keep such files in a folder under the config directory outside `www`, or in
  the media directory. The card's own JavaScript file is public code and is fine to serve.
- **No personal data in names.** An entry titled with the account email put the email into the
  device name and into every entity's friendly name: visible to every user, on every card that
  shows the device, and in screenshots people share. Use a neutral name, such as the service
  name followed by "account".
- **A license that is yours to give** (section 1).

## 4. After the merge

- Rewrite the install section of the README; every approval asked for it. Lead with searching
  for the `name` from `hacs.json` in HACS (recent versions of Home Assistant also list it in the
  Marketplace search) and with the My Home Assistant button, keep adding a custom repository as
  a fallback, and drop any line saying the repository is not in the default store yet.
- For a plugin, say that HACS adds the dashboard resource itself; keep the manual steps (copy
  the file to `www/`, add `/local/<file>.js` as a JavaScript module resource) for people
  without HACS.
- Change the badge from `HACS-Custom` to `HACS-Default`.
