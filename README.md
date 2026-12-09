# Testing an ASP.NET Core API with Bruno on Windows

A demo that shows how to test an ASP.NET Core Web API with the [Bruno](https://www.usebruno.com/) API client, from your first request to a CI pipeline.

- `src/ProductCatalog.Api`: a .NET 10 Web API with one controller, `ProductsController` (create, read, update, delete), protected by an API key
- `api-tests`: the Bruno collection that tests it. Every request is a plain-text `.bru` file you can commit to Git.
- `.github/workflows/api-tests.yml`: runs the collection in GitHub Actions on every push and pull request and saves an HTML report

The products are kept in memory to keep the demo focused on testing, so they reset when the API restarts. This is not a production pattern.

## What you need

- Windows 10 or 11
- [.NET 10 SDK](https://dotnet.microsoft.com/download) or later (`winget install Microsoft.DotNet.SDK.10`)
- [Bruno](https://www.usebruno.com/downloads) (`winget install Bruno.Bruno`)
- [Node.js](https://nodejs.org/) 22 or later, only for the Bruno CLI (`winget install OpenJS.NodeJS.LTS`)

Tested with .NET SDK 10.0.200, Bruno 4.2, Bruno CLI 4.2.0 and Node.js 22.14.0.

> **About `global.json`.** The repo's `global.json` sets the lowest .NET SDK it accepts: `10.0.100`, the first .NET 10 SDK, with `rollForward: latestMajor`. Any .NET 10 SDK or newer (.NET 11, 12 and so on) works, and `dotnet` uses the newest one installed. .NET 8 and 9 SDKs can't build the project, because it targets `net10.0`.
>
> If `dotnet` stops with **"A compatible .NET SDK was not found"**, run `dotnet --list-sdks`. You have no .NET 10 or newer SDK, so install one (`winget install Microsoft.DotNet.SDK.10`).

## Set up the API key

Every `/api` request must send an `X-Api-Key` header. The API and Bruno each need the same key, and both copies are already in the repo, so there is nothing to set up:

| Who uses it | Where it is |
|---|---|
| The API | `ApiKey` in `src/ProductCatalog.Api/appsettings.Development.json` |
| Bruno | `API_KEY` in `api-tests/.env` |

Both are set to the demo key `local-dev-key`. To change it, change both files.

```powershell
git clone https://github.com/Sweta-Jha/bruno-aspnetcore-api-testing.git
cd bruno-aspnetcore-api-testing
```

> **The key is committed only to keep this demo simple.** In a real project, never commit keys to Git:
>
> - Keep the API key in [user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) on your machine (`dotnet user-secrets set ApiKey <your-key> --project src\ProductCatalog.Api`), and in environment variables or a vault such as Azure Key Vault on servers. Both override `appsettings.Development.json`.
> - Add `.env` to `.gitignore`, and commit a `.env.sample` with placeholder values that each developer copies to `.env`.

## Run the API

```powershell
dotnet run --project src\ProductCatalog.Api
```

The API listens on `http://localhost:5080`. If it refuses to start with "ApiKey is not set", you are not running in the Development environment.

## Test it with Bruno

1. Open Bruno and choose **Open Collection**.
2. Select the `api-tests` folder.
3. In the top-right environment list, pick **Local**.
4. Right-click the **Product API** collection and choose **Run** to run all requests.

The collection sets the API key once, in `api-tests/collection.bru`. Each request uses `auth: inherit`, so it sends that key without repeating it.

### Products folder: the life of one product

These run in order. **Create Product** must run first, because it saves the new id in the `productId` variable that the next requests use.

| Request | What it checks |
|---|---|
| Get All Products | returns 200 and the seeded list |
| Create Product | returns 201 and a `Location` header, saves the new id as `productId` |
| Get Product By Id | finds the product and has exactly the fields `id`, `name`, `price`, `stock` |
| Update Product | the new price and stock are saved |
| Delete Product | returns 204 |
| Get Deleted Product | returns 404, so the product is really gone |

### Error Cases folder: requests that should fail

These do not depend on each other or on the Products folder.

| Request | What it checks |
|---|---|
| Create Invalid Product | returns 400 and names both invalid fields |
| Update Missing Product | returns 404 for an id that does not exist |
| Missing API Key | returns 401 when the key is not sent |

Each request also has a **Docs** tab in Bruno that explains why it is there.

## Run it from the command line

Keep the API running in its own terminal and run these commands in a second one:

```powershell
npm install -g @usebruno/cli@4.2.0
cd api-tests
bru run --env Local --reporter-html results/report.html
```

`bru run` exits with `0` when every check passes, with `1` when any check fails, and with another non-zero code if the run can't finish (for example, when the `results` folder is missing), so it can fail a CI build. Open `results/report.html` in a browser to see each request, response and check.

## CI

`.github/workflows/api-tests.yml`:

1. installs the latest .NET 10 SDK and builds the API;
2. creates a random API key for this run only, hides it in the logs and writes it to `api-tests/.env` in place of the demo key;
3. starts the API with that key and waits until it answers;
4. runs the collection, which reads the same key from `api-tests/.env`;
5. uploads the HTML and JUnit reports as the `bruno-report` artifact, even when a check fails.

A failed check fails the job.
