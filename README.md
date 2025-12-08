# IGP Earthquake Scraper – AWS Lambda & DynamoDB

AWS Lambda endpoint that fetches latest earthquakes from IGP Peru's public API and stores the last 10 events in DynamoDB.

Managed with Serverless Framework.

## How It Works

1. Lambda calls: `https://ultimosismo.igp.gob.pe/api/ultimo-sismo/ajaxb/2025`
2. Parses JSON response (reverses to get most recent first)
3. Keeps **first 10 events**
4. Extracts for each event:
   - `Reporte_sismico` (code/id)
   - `Referencia`
   - `Fecha_hora_local`
   - `Magnitud`
   - `Profundidad`
   - `Latitud`
   - `Longitud`
5. Clears existing items in `TablaWebScrappingIgp` DynamoDB table
6. Inserts 10 new records with:
   - `id` = UUID
   - `numero` = "1".."10"
7. Returns JSON with total inserted and data array

## AWS Stack

**serverless.yml configuration:**

- **Runtime:** Python 3.12
- **Service:** `api-web-scraping-igp`
- **Function:** `scrape_table`
  - Handler: `scrap_table_igp.lambda_handler`
  - Event: `GET /scrape/table` (API Gateway HTTP)
- **DynamoDB:** `TablaWebScrappingIgp`
  - Partition key: `id` (string)
  - Billing: `PAY_PER_REQUEST`

## Endpoint

### GET `/scrape/table`

**Request:**
```bash
curl https://.execute-api..amazonaws.com/dev/scrape/table
```

**Response (200):**
```json
{
  "message": "Se insertaron 10 registros sísmicos",
  "total": 10,
  "data": [
    {
      "id": "...",
      "numero": "1",
      "Reporte_sismico": "...",
      "Referencia": "...",
      "Fecha_hora_local": "...",
      "Magnitud": "...",
      "Profundidad": "...",
      "Latitud": "...",
      "Longitud": "..."
    }
  ]
}
```

## Dependencies

**requirements.txt:**
```
requests
beautifulsoup4
boto3
```

## Deploy
```bash
npm install -g serverless
sls deploy --stage dev
```

Serverless outputs API Gateway URL. Append `/scrape/table` to trigger Lambda.

## Remove Stack
```bash
sls remove --stage dev
