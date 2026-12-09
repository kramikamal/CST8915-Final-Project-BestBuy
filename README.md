# CST8915 Final Project: A Cloud-Native Store for Best Buy

- **Student Name**: Kamal Krami
- **Student ID**: 041273436
- **Course**: CST8915 Full-stack Cloud-native Development
- **Semester**: Fall 2026

## Manager Pitch Video

🎥 [Watch the Manager Pitch](https://youtu.be/iWLOmZy7j-M)

## What I Built

I built a demo online store for Best Buy that runs on Azure Kubernetes Service (AKS).

- A **customer** orders electronics in the **Best Buy Demo Store**.
- An **employee** completes the order in the **Employee Portal**.
- The orders go through **Azure Service Bus** and are saved in **Azure Cosmos DB**.
- A **manager** can see which products bring the most revenue in **Azure Data Explorer**.
- Each service has its own **GitHub Actions** pipeline that builds, tests and deploys it.

## Architecture

![Architecture diagram](./Architecture/architecture.png)

**How an order moves through the system:**

1. The customer places an order in the store-front.
2. The store-front sends the order to the order-service.
3. The order-service sends the order to the `orders` queue in Azure Service Bus.
4. The makeline-service reads the order from the queue.
5. The makeline-service saves the order in Azure Cosmos DB, with `status 0` (pending).
6. The employee completes the order in the store-admin, and the status changes to `2` (completed).
7. A data connection copies the orders from Cosmos DB to Azure Data Explorer.
8. The manager runs a query in Azure Data Explorer to answer a business question.

## Application Components

| Component | What it does | Source Code | Docker Hub Image | Successful GitHub Actions Run |
| --- | --- | --- | --- | --- |
| store-front | Website for customers | [store-front-bestbuy](https://github.com/kramikamal/store-front-bestbuy) | [kamalkrami/store-front:bestbuy](https://hub.docker.com/r/kamalkrami/store-front) | [Run](https://github.com/kramikamal/store-front-bestbuy/actions/runs/48344878050) |
| store-admin | Website for employees | [store-admin-bestbuy](https://github.com/kramikamal/store-admin-bestbuy) | [kamalkrami/store-admin:bestbuy](https://hub.docker.com/r/kamalkrami/store-admin) | [Run](https://github.com/kramikamal/store-admin-bestbuy/actions/runs/48344887404) |
| order-service | Sends new orders to Service Bus | [order-service-bestbuy](https://github.com/kramikamal/order-service-bestbuy) | [kamalkrami/order-service:bestbuy](https://hub.docker.com/r/kamalkrami/order-service) | [Run](https://github.com/kramikamal/order-service-bestbuy/actions/runs/48344912090) |
| product-service | Electronics catalog | [product-service-bestbuy](https://github.com/kramikamal/product-service-bestbuy) | [kamalkrami/product-service:bestbuy](https://hub.docker.com/r/kamalkrami/product-service) | [Run](https://github.com/kramikamal/product-service-bestbuy/actions/runs/48344910981) |
| makeline-service | Reads orders from Service Bus and saves them in Cosmos DB | [makeline-service-bestbuy](https://github.com/kramikamal/makeline-service-bestbuy) | [kamalkrami/makeline-service:bestbuy](https://hub.docker.com/r/kamalkrami/makeline-service) | [Run](https://github.com/kramikamal/makeline-service-bestbuy/actions/runs/48344934986) |
| virtual-customer | Creates test orders | [virtual-customer-bestbuy](https://github.com/kramikamal/virtual-customer-bestbuy) | [kamalkrami/virtual-customer:bestbuy](https://hub.docker.com/r/kamalkrami/virtual-customer) | [Run](https://github.com/kramikamal/virtual-customer-bestbuy/actions/runs/48351768223) |
| virtual-worker | Completes test orders | [virtual-worker-bestbuy](https://github.com/kramikamal/virtual-worker-bestbuy) | [kamalkrami/virtual-worker:bestbuy](https://hub.docker.com/r/kamalkrami/virtual-worker) | [Run](https://github.com/kramikamal/virtual-worker-bestbuy/actions/runs/48344954825) |

Each pipeline has 4 jobs: **Build → Test → Release → Deploy**. It builds the Docker image, pushes it to Docker Hub with the `bestbuy` tag, and updates the Deployment in AKS.

My Kubernetes files are in the [`Deployment Files`](./Deployment%20Files) folder:

- [`config-maps.yaml`](./Deployment%20Files/config-maps.yaml): the Service Bus and Cosmos DB addresses.
- [`secrets.example.yaml`](./Deployment%20Files/secrets.example.yaml): the structure of the Secret with fake values.
- [`bestbuy-all-in-one.yaml`](./Deployment%20Files/bestbuy-all-in-one.yaml): the 5 application services.
- [`admin-tasks.yaml`](./Deployment%20Files/admin-tasks.yaml): the virtual customer and the virtual worker.

> **Note:** The real `secrets.yaml` file is not in this repository, because it has the Azure keys. It is blocked by `.gitignore`.

## Starter Code and What I Changed

I started from the **Algonquin Pet Store (On Steroids)** from the course, using my own repositories from Lab 8 and Lab 9.

What I built or changed:

- **Best Buy catalog:** I replaced the pet products with 10 electronics products in `product-service`.
- **Best Buy design:** I changed the name, the colours, the logo and the product pictures in `store-front` and `store-admin`.
- **Managed services:** I removed the RabbitMQ and MongoDB StatefulSets. The app now uses Azure Service Bus and Azure Cosmos DB, with a ConfigMap and a Secret.
- **No AI service:** I removed the `ai-service`, because Best Buy does not need it for this workflow and it needs a paid OpenAI key.
- **Virtual customer:** I changed it to use the real Best Buy prices and products 1 to 10.
- **CI/CD:** I reused my Lab 9 pipeline in all 7 repositories, and I added it to the virtual customer and the virtual worker.
- **Analytics:** I created the Azure Data Explorer table, the data connection and the queries in the [`Analytics`](./Analytics) folder.

## Azure Services and Why I Chose Them

| Service | What it does in my project | Why I chose it |
| --- | --- | --- |
| **Azure Kubernetes Service (AKS)** | Runs all my containers | We used it in Labs 6 to 9. It restarts Pods by itself, and it can scale. |
| **Azure Service Bus (Basic)** | Message broker between order-service and makeline-service | The orders are saved safely by Azure. In Lab 7, my orders were lost when the RabbitMQ Pod was deleted. |
| **Azure Cosmos DB for NoSQL (Serverless)** | Saves the orders and their status | The makeline-service already supports it, so I only changed the settings. Serverless is cheap when there is not a lot of traffic. |
| **Azure Data Explorer (Dev/Test)** | Answers the manager's question | It is a managed analytics service from our Week 3 lecture. It reads the orders from Cosmos DB with a data connection, without any code. |

There is no doubt that managed services make the store easier to run. First, Azure takes care of the servers, the updates and the backups. Second, the orders are saved outside the cluster, so they are safe even if a Pod restarts. Third, I did not need to change the code, only the configuration.

### Trade-offs I Considered

- **Service Bus Basic vs Standard:** Basic only has queues, but I only need one queue, and it costs almost nothing. Standard has topics, but it adds a fixed monthly price.
- **Azure Data Explorer cost:** It is about half of my monthly cost, even if 10,000 orders is a small amount of data. I chose it because it needs no code and it is easy to prove the result. In a real store, I would start it only during business hours to save money.
- **AKS Free tier:** It is good for a prototype, but it has no uptime SLA. For a real Best Buy store, the Standard tier is better.
- **Keys vs Managed Identity:** I used access keys in a Kubernetes Secret, like in the labs. Each service has its own key with only the rights it needs: `sender` can only send and `listener` can only read.

Overall, given all these points, it is clear that these services give a reliable store at a low cost for a prototype.

## Business Analytics

**Manager question:** *Which products bring Best Buy the most revenue?*

**How I got the data:** The virtual customer created orders with the real Best Buy prices, and the virtual worker completed some of them. Azure Data Explorer read the orders from Cosmos DB with a data connection. The query is in [`Analytics/analytics-queries.kql`](./Analytics/analytics-queries.kql).

**Result (81 orders):**

| Rank | Product | Units Sold | Orders | Revenue (CAD) |
| --- | --- | --- | --- | --- |
| 1 | 14-inch Laptop | 29 | 17 | 26,099.71 |
| 2 | 128 GB Smartphone | 31 | 18 | 24,799.69 |
| 3 | 55-inch 4K Smart TV | 34 | 22 | 22,099.66 |
| 4 | Noise-Cancelling Headphones | 39 | 21 | 13,649.61 |
| 5 | 10-inch Tablet | 24 | 16 | 10,799.76 |
| 6 | 27-inch Monitor | 31 | 17 | 9,299.69 |
| 7 | Fitness Smartwatch | 24 | 14 | 6,719.76 |
| 8 | Wireless Earbuds | 26 | 15 | 4,679.74 |
| 9 | Portable Bluetooth Speaker | 29 | 17 | 3,769.71 |
| 10 | Wireless Game Controller | 43 | 25 | 3,439.57 |
| | **Total** | | **81** | **125,356.90** |

![Analytics result](./Images/analytics-table.png)
![Analytics chart](./Images/analytics-chart.png)

**Answer for the manager:**

- The **14-inch Laptop**, the **Smartphone** and the **Smart TV** bring about **58%** of the revenue.
- The **Wireless Game Controller** sells the **most units (43)**, but it brings the **least revenue**. A popular product is not always the most profitable.

### How I Know the Result Is Correct

**Proof 1: Test with orders I know.** Before the big test, I emptied the database and placed 5 orders myself. I calculated the answer by hand first.

| Product | By hand | Azure Data Explorer |
| --- | --- | --- |
| 14-inch Laptop | 2 units, 1,799.98 | 2 units, 1,799.98 ✅ |
| 55-inch 4K Smart TV | 1 unit, 649.99 | 1 unit, 649.99 ✅ |
| Wireless Earbuds | 2 units, 359.98 | 2 units, 359.98 ✅ |
| Noise-Cancelling Headphones | 1 unit, 349.99 | 1 unit, 349.99 ✅ |
| Wireless Game Controller | 4 units, 319.96 | 4 units, 319.96 ✅ |
| **Total** | **5 orders, 10 units, 3,479.90** | **5 orders, 10 units, 3,479.90** ✅ |

![Proof 1](./Images/proof1.png)

**Proof 2: Compare with Cosmos DB.** After the virtual customer created more orders, I compared the totals in Cosmos DB and in Azure Data Explorer.

| Check | Cosmos DB (source) | Azure Data Explorer (analytics) |
| --- | --- | --- |
| Number of orders | 81 | 81 ✅ |
| Total revenue | 125,356.90 | 125,356.90 ✅ |

![Proof 2](./Images/proof2.png)

**Proof 3: An updated order is not counted twice.** When the employee completed order `9951`, Cosmos DB sent a second version of it, so the `Orders` table had 6 rows for 5 orders. My query uses `arg_max(_ts, *) by orderId` to keep only the latest version, so the result stayed at **5 orders and 3,479.90**.

## Monthly Cost Estimate (CAD)

**Assumptions:**

- **Region:** Canada Central, because Best Buy Canada should keep its customer data in Canada. (My prototype runs in Sweden Central, because some VM sizes were not available for my Azure for Students subscription in Canada.)
- **Workload:** 10,000 orders per month, about 2.5 products per order.
- **Time:** 730 hours per month, everything running all the time.
- **Prices:** pay-as-you-go prices in CAD, before student credits.

| # | Service | Tier / Size | Price (CAD) | Usage per Month | Monthly Cost (CAD) |
| --- | --- | --- | --- | --- | --- |
| 1 | AKS control plane | Free tier | 0 | 1 cluster | 0.00 |
| 2 | AKS nodes | 2 × B2s_v2 (Linux) | 0.1303 / hour | 2 × 730 hours | 190.24 |
| 3 | Node disks | 2 × Premium SSD P10 | 28.2177 / month | 2 disks | 56.44 |
| 4 | Public IP addresses | 3 × Standard static | 0.0072 / hour | 3 × 730 hours | 15.77 |
| 5 | Load Balancer | Standard | 0.0358 / hour + 0.0072 / GB | 730 hours + 1 GB | 26.14 |
| 6 | Azure Service Bus | Basic | 0.0716 / million operations | 0.2 million operations | 0.01 |
| 7 | Azure Cosmos DB | NoSQL, Serverless | 0.3860 / million RU | 6 million RU | 2.32 |
| 8 | Azure Data Explorer (engine) | Dev/Test, D11_v2 | 0.2620 / hour | 730 hours | 191.26 |
| 9 | Azure Data Explorer (data management) | D1_v2 | 0.1002 / hour | 730 hours | 73.15 |
| 10 | GitHub Actions and Docker Hub | Free (public repositories) | 0 | 7 pipelines | 0.00 |
| | **Total** | | | | **555.32** |

That is about **0.06 CAD per order**.

**How I calculated the usage:**

- **Service Bus:** about 20 operations per order (send, read, complete and checking the queue), so 10,000 × 20 = 0.2 million operations.
- **Cosmos DB:** about 20 RU per order (save + status update) = 0.2 million RU. The data connection to Azure Data Explorer reads Cosmos DB all the time, about 2 RU every second = 5.3 million RU. Total: about 6 million RU.
- **Azure Data Explorer:** a Dev/Test cluster has one engine node and one small data management node. Microsoft does not charge the Data Explorer markup for Dev/Test clusters.

**How Best Buy could save money:**

| Idea | New Cost (CAD) | Saving per Month (CAD) |
| --- | --- | --- |
| Run Azure Data Explorer only during business hours (22 days × 10 hours) | 79.68 instead of 264.41 | 184.72 |
| Reserve the 2 AKS nodes for 1 year (673.80 per node per year) | 112.30 instead of 190.24 | 77.94 |
| **Total with both ideas** | **about 292.66** | **about 47% cheaper** |

**Pricing sources:**

- [Azure Retail Prices API](https://learn.microsoft.com/rest/api/cost-management/retail-prices/azure-retail-prices) (the official Microsoft price list, `currencyCode='CAD'`, region `canadacentral`)
- [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/)
- [Azure Service Bus pricing](https://azure.microsoft.com/pricing/details/service-bus/)
- [Azure Cosmos DB pricing](https://azure.microsoft.com/pricing/details/cosmos-db/)
- [Azure Data Explorer pricing](https://azure.microsoft.com/pricing/details/data-explorer/) and [pricing calculator guide](https://learn.microsoft.com/azure/data-explorer/pricing-calculator)
- [Azure Virtual Machines pricing](https://azure.microsoft.com/pricing/details/virtual-machines/linux/) and [Managed Disks pricing](https://azure.microsoft.com/pricing/details/managed-disks/)
- [Ingest data from Cosmos DB into Azure Data Explorer](https://learn.microsoft.com/azure/data-explorer/ingest-data-cosmos-db-connection) (for the change feed RU cost)

## Deployment Instructions

### 1. Create the Azure resources (Azure portal)

1. **Resource group:** create `BestBuyRG` in **Sweden Central**.
2. **AKS cluster:** go to **Kubernetes services → Create → Kubernetes cluster**.
   - Name: `BestBuyCluster`, pricing tier: **Free**
   - Node pool: **2 nodes**, size **Standard_B2s_v2**
   - Then click **Connect** on the cluster page and follow the steps to connect `kubectl` to the cluster, like in Lab 6.
3. **Service Bus:** go to **Service Bus → Create**.
   - Pricing tier: **Basic**
   - Create a queue called `orders`.
   - In the queue, go to **Shared access policies** and add 2 policies: `sender` (**Send**) and `listener` (**Listen**).
4. **Cosmos DB:** go to **Azure Cosmos DB → Create → Azure Cosmos DB for NoSQL**.
   - Capacity mode: **Serverless**
   - In **Data Explorer**, create the database `orderdb` and the container `orders` with the partition key `/storeId`.

### 2. Deploy the application

1. In `config-maps.yaml`, change the Service Bus and Cosmos DB names to yours.
2. Copy `secrets.example.yaml` to `secrets.yaml`, and put the 3 keys from the Azure portal (the 2 Service Bus policies and the Cosmos DB primary key).
3. Apply the files in this order:

```bash
kubectl apply -f "Deployment Files/config-maps.yaml"
kubectl apply -f "Deployment Files/secrets.yaml"
kubectl apply -f "Deployment Files/bestbuy-all-in-one.yaml"
kubectl apply -f "Deployment Files/admin-tasks.yaml"
kubectl get pods
kubectl get services
```

4. Open the **EXTERNAL-IP** of `store-front` (customers) and `store-admin` (employees) in the browser.

### 3. Set up CI/CD

In each of the 7 repositories, go to **Settings → Secrets and variables → Actions** and add:

| Type | Name | Value |
| --- | --- | --- |
| Secret | `DOCKER_USERNAME` | My Docker Hub username |
| Secret | `DOCKER_PASSWORD` | My Docker Hub access token |
| Secret | `KUBE_CONFIG_DATA` | My AKS kubeconfig in base64 |
| Variable | `DOCKER_IMAGE_NAME` | For example `store-front:bestbuy` |
| Variable | `DEPLOYMENT_NAME` | For example `store-front` |
| Variable | `CONTAINER_NAME` | For example `store-front` |

Every push to `main` starts the pipeline: **Build → Test → Release → Deploy**.

### 4. Set up the analytics

1. In the portal, go to **Azure Data Explorer clusters → Create**. Choose **Dev/Test** and the size `Dev(No SLA)_Standard_D11_v2`. Then add a database called `bestbuy`.
2. Run the commands in [`Analytics/setup-table.kql`](./Analytics/setup-table.kql) to create the `Orders` table and its mapping.
3. On the cluster page, go to **Getting started → Create data connection → Cosmos DB**, and connect `orderdb/orders` to the `Orders` table with the mapping `OrdersMapping`.
4. Run the queries in [`Analytics/analytics-queries.kql`](./Analytics/analytics-queries.kql).

## Challenges and Troubleshooting

**1. The second AKS node failed.**

- **Problem:** The node pool was in `Failed` state with only 1 node.
- **What I tried:** First, I checked my vCPU quota (4 of 6 used), so it was not a quota problem. Then I read the activity log. It showed `VMExtensionError_AptUpdateTimeout`: the node could not reach `packages.microsoft.com` during its setup.
- **Result:** It was a temporary network problem. I deleted the cluster and created it again with the same settings, and both nodes were `Ready`.

**2. The product pictures were broken.**

- **Problem:** After the deploy, the logo worked, but the product pictures did not show.
- **What I tried:** I compared the two paths. The logo was at `/store-logo.svg`, and the pictures were at `/products/...`. In the store-front `nginx.conf`, every path that starts with `/products` is sent to the product-service API.
- **Result:** I moved the pictures to `/images/`, pushed the change, and the pipelines deployed the fix.

**3. The Azure Data Explorer size was not available.**

- **Problem:** The size `Standard_E2a_v4` was not supported in Sweden Central.
- **What I tried:** I checked which Dev/Test sizes are available in my region.
- **Result:** Only `Dev(No SLA)_Standard_D11_v2` was available, so I used it.

**4. The orders waited in the queue.**

- **What I saw:** After I placed 5 orders, Service Bus showed 5 messages in the queue. They only moved to Cosmos DB when the Employee Portal opened the orders page.
- **What I learned:** This is the asynchronous hand-off. The orders stay safe in Service Bus until the makeline-service reads them, so no order is lost.

**5. Saving my Azure credit.**

- I stopped the Azure Data Explorer cluster when I did not need it, and the data connection continued from where it stopped when I started it again. I also stopped the AKS cluster at night.

## What I Learned

In this project, I learned how to connect AKS to Azure managed services with ConfigMaps and Secrets, how a message broker keeps orders safe, and how to prove that an analytics result is correct. I also learned that the cost of a cloud solution depends a lot on which services run all the time.

## AI Use Disclosure

I used **AI** as a helper during this project. It helped me plan the steps, understand errors, prepare commands and YAML changes, find the official Azure prices, and correct the English of this README. I ran and tested everything myself on my own Azure account. I checked the analytics result by hand (Proof 1) and compared it with Cosmos DB (Proof 2).

## Sources

- [Microsoft Learn: What is Azure Service Bus?](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-messaging-overview)
- [Microsoft Learn: Azure Cosmos DB for NoSQL](https://learn.microsoft.com/azure/cosmos-db/nosql/)
- [Microsoft Learn: Use PaaS services with an AKS cluster](https://learn.microsoft.com/azure/aks/tutorial-kubernetes-paas-services)
- [Microsoft Learn: What is Azure Data Explorer?](https://learn.microsoft.com/azure/data-explorer/data-explorer-overview)
- [Microsoft Learn: Ingest data from Cosmos DB into Azure Data Explorer](https://learn.microsoft.com/azure/data-explorer/ingest-data-cosmos-db-connection)
- [Course starter code: Algonquin Pet Store (On Steroids)](https://github.com/ramymohamed10)
