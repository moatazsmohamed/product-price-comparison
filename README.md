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
