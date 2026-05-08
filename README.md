# PhotoVault Cloud

PhotoVault Cloud is a cloud-native photo gallery and archive web app built with Node.js, Express, Azure App Service, Azure Cosmos DB, Azure Blob Storage, and Application Insights.

## Features

- Creator studio login using an environment-based access code.
- Creator photo upload with title, caption, location, and people metadata.
- Consumer gallery for browsing and searching photos.
- Image detail page with comments and ratings.
- REST endpoints for health checks and image data.
- Azure Cosmos DB support for metadata, comments, and ratings.
- Azure Blob Storage support for uploaded image files.
- Application Insights support for requests, response time, failures, and performance evidence.
- Local fallback mode for first-run testing without Azure backend services.

## Local run

```bash
npm install
npm start
```

Open:

```text
http://localhost:3000
```

Default creator access code:

```text
creator123
```

## Azure App Service settings

Add these values in Azure App Service environment variables / application settings:

```text
NODE_ENV=production
CREATOR_CODE=creator123
SESSION_SECRET=replace-with-a-long-random-secret
SESSION_COOKIE_SECURE=false

COSMOS_ENDPOINT=https://your-cosmos-account.documents.azure.com:443/
COSMOS_KEY=your-cosmos-primary-key
COSMOS_DATABASE_NAME=photovaultdb
COSMOS_IMAGES_CONTAINER=images
COSMOS_COMMENTS_CONTAINER=comments
COSMOS_RATINGS_CONTAINER=ratings

AZURE_STORAGE_CONNECTION_STRING=your-storage-connection-string
AZURE_STORAGE_CONTAINER_NAME=media-images

APPLICATIONINSIGHTS_CONNECTION_STRING=your-application-insights-connection-string
```

Keep `SESSION_COOKIE_SECURE=false` for the first deployment test. After confirming login works over HTTPS, it may be changed to `true`.

## Cosmos DB setup

Use Azure Cosmos DB for NoSQL.

| Container | Partition key |
|---|---|
| images | `/creatorId` |
| comments | `/imageId` |
| ratings | `/imageId` |

## Blob Storage setup

Create one private blob container:

```text
media-images
```

## Useful checks after deployment

```text
/health
/api/images
/api/images/:id
```

The `/health` endpoint should show Azure Cosmos DB and Azure Blob Storage when the cloud variables are configured correctly.
