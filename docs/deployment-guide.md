# Deploying the microservices to IBM Cloud Code Engine

Run these commands inside the Skills Network lab (or any machine with the IBM Cloud CLI and
Docker). Replace `<namespace>` with your IBM Cloud Container Registry namespace.

## 1. Log in and create a Code Engine project

```bash
ibmcloud login --apikey <API_KEY> -r us-south
ibmcloud ce project create --name price-comparison
ibmcloud ce project select --name price-comparison
```

## 2. Build and push the three images

```bash
ibmcloud cr login

docker build -t us.icr.io/<namespace>/products-service:1 products-service
docker push us.icr.io/<namespace>/products-service:1

docker build -t us.icr.io/<namespace>/dealers-service:1 dealers-service
docker push us.icr.io/<namespace>/dealers-service:1

docker build -t us.icr.io/<namespace>/frontend:1 frontend
docker push us.icr.io/<namespace>/frontend:1
```

## 3. Deploy the two back-end microservices

```bash
ibmcloud ce application create --name products-service \
  --image us.icr.io/<namespace>/products-service:1 --port 3000
ibmcloud ce application get --name products-service

ibmcloud ce application create --name dealers-service \
  --image us.icr.io/<namespace>/dealers-service:1 --port 8080
ibmcloud ce application get --name dealers-service
```

Copy the two public URLs printed by `application get` (they look like
`https://products-service.xxxxxx.us-south.codeengine.appdomain.cloud`).

## 4. Point the frontend to the deployed APIs

Edit `frontend/html/index.html`:

```js
let produrl = "https://products-service.xxxxxx.us-south.codeengine.appdomain.cloud/"
let dealerurl = "https://dealers-service.xxxxxx.us-south.codeengine.appdomain.cloud/"
```

Then rebuild and redeploy the frontend:

```bash
docker build -t us.icr.io/<namespace>/frontend:1 frontend
docker push us.icr.io/<namespace>/frontend:1
ibmcloud ce application create --name frontend \
  --image us.icr.io/<namespace>/frontend:1 --port 5001
ibmcloud ce application get --name frontend
```

## 5. Verify

Open the frontend URL:

- The products dropdown is filled from the products service.
- Selecting a product lists its dealers.
- Selecting a dealer shows that dealer's price.
- Selecting **All Dealers** shows the price table for every dealer.

## Screenshots to capture for the submission

1. Successful deployment of the products service (`ibmcloud ce application get`).
2. Successful deployment of the dealers service.
3. The cloned frontend repository.
4. `index.html` after changing the two API URLs.
5. Successful deployment of the frontend.
6. Home page with the products in the dropdown.
7. A product selected, showing its dealers.
8. A dealer selected, showing the price.
9. **All Dealers** selected, showing every price.

Screenshots 6-9 are already available locally in `docs/screenshots/`.
