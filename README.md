<!-- Project profile: repository-derived identity and capability summary. Existing documentation follows unchanged. -->

# Product Price Comparison · Microservices Coursework

> **One product, multiple dealers, three small services.**

*IBM full-stack JavaScript certificate final project · educational exercise*

<p align="center"><img src="docs/screenshots/01-home.png" alt="Existing coursework screenshot: product dropdown" width="740" /><br/><em>Existing coursework screenshot: product dropdown</em></p>

## Project at a glance

A microservices exercise that compares product prices across dealers through small independent Node.js APIs.

- Product service supplies available products.
- Dealer service returns one dealer's pricing or all prices.
- Frontend consumes both REST APIs and presents the selected comparison; documentation covers local setup and deployment exercise.

| Identity & build | Details |
|---|---|
| Visual identity | Existing simple comparison interface, light aqua #D6EEEE table treatment; no independent brand logo claimed. |
| Technology | Node.js · Express · JavaScript · REST APIs · Docker/Kubernetes exercise |
| Scope | Coursework demonstration, preserving IBM course attribution; not a verified commercial price data provider or deployed service. |

**Explore:** [Product service](products-service) · [Dealer service](dealers-service) · [Frontend](frontend) · [Comparison screenshot](docs/screenshots/04-all-dealers.png)

_This profile is based on the repository's existing source, assets and documentation; configured links are not a fresh live deployment or test claim._

---

## Original project documentation

# Product Price Comparison - Microservices

Final project for the IBM Full-Stack JavaScript Developer certificate
(course: *Application Development using Microservices and Serverless*).

Three microservices that together compare the price of a product across dealers:

| Service | Folder | Port | Description |
| --- | --- | --- | --- |
| Products service | `products-service` | 3000 | Node.js/Express REST API with the product list (`/products`, `/products/:name`) |
| Dealers service | `dealers-service` | 8080 | Node.js/Express REST API with dealer prices (`/price/:dealer/:product`, `/allprice/:product`) |
| Frontend | `frontend` | 5001 | Express server that serves the UI; the UI calls both APIs |

## Run locally

```bash
# Terminal 1
cd products-service && npm install && npm start

# Terminal 2
cd dealers-service && npm install && npm start

# Terminal 3
cd frontend && npm install && node app.js
```

Open http://localhost:5001:

1. Choose a product from the dropdown.
2. Choose a dealer to see that dealer's price, or choose **All Dealers** to see every price.

The API URLs used by the UI are set in `frontend/html/index.html`:

```js
let produrl = "http://localhost:3000/"
let dealerurl = "http://localhost:8080/"
```

## Deploy to IBM Cloud Code Engine

See [docs/deployment-guide.md](docs/deployment-guide.md).

## Screenshots

- `docs/screenshots/01-home.png` - home page with the products loaded in the dropdown
- `docs/screenshots/02-dealers.png` - dealers listed for the selected product
- `docs/screenshots/03-dealer-price.png` - price shown for one dealer
- `docs/screenshots/04-all-dealers.png` - table with every dealer price

## Integration smoke checklist

With all three local services running, verify product loading, dealer selection, one-dealer prices and all-dealer prices; then stop one API and observe the frontend failure behavior. These are manual review steps, not a reported CI pass. This is a coursework demonstration.
