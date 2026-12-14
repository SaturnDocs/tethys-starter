# Tethys Starter Kit

Use this starter kit to start a SaturnDocs site on the Tethys design. See the site at https://tethys-starter.saturndocs.net.
The site starts as a starter kit of 14 pages in `docs/pages/`, in 3 tabs.
The **Guides** tab shows how to write, check, design, and publish docs on SaturnDocs.
Each guide also uses the components that it describes.
The **API reference** tab shows a sample API from `docs/openapi/openapi.yaml`, and the **Changelog** tab shows sample release notes.

Read the starter kit, then replace its pages with pages about your product.
Replace the sample specification with your own, or delete it.
Set `name` and `description` in `docs/docs.json` for your product.

## Choose a design

The site uses the Tethys design, with the colors and the mark of the Tethys Starter Kit. Set `colors`, `logo`, and `favicon` in `docs/docs.json` for your product. The mark is `docs/public/brand/starter-mark.svg`.

The Rhea, Phoebe, Mimas, Dione, Enceladus, and Iapetus designs are also available. To switch, run this command from the repository root:

```sh
node designs/apply.mjs rhea
```

`designs/README.md` describes the designs. Each design has a starter kit: [Rhea Starter Kit](https://github.com/SaturnDocs/rhea-starter), [Phoebe Starter Kit](https://github.com/SaturnDocs/phoebe-starter), [Tethys Starter Kit](https://github.com/SaturnDocs/tethys-starter), [Mimas Starter Kit](https://github.com/SaturnDocs/mimas-starter), [Dione Starter Kit](https://github.com/SaturnDocs/dione-starter), [Enceladus Starter Kit](https://github.com/SaturnDocs/enceladus-starter), and [Iapetus Starter Kit](https://github.com/SaturnDocs/iapetus-starter).

## Create the repository on GitHub

Choose **Use this template**, then **Create a new repository**. Name your repository and create it.

## Create the repository with a coding agent

Ask your coding agent to run this command. Replace `<name>` with your new repository name.

```sh
gh repo create <name> --private --template SaturnDocs/tethys-starter --clone
```

## Connect the repository

1. Open the SaturnDocs dashboard.
2. Install the SaturnDocs GitHub App on your new repository.
3. Select your repository, set the branch to `main`, and set the docs folder to `docs`.
4. Connect the repository. SaturnDocs starts the first build at once.

## Check changes locally

Run the check from the repository root before each push.

```sh
npx saturndocs@latest check docs
```

Fix every error. Push to the connected branch to publish your changes.
