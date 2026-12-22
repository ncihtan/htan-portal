# HTAN Data Portal

This repo contains the code for the [Human Tumor Atlas Network Data Portal](https://humantumoratlas.org/)

## Framework

This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/zeit/next.js/tree/canary/packages/create-next-app)

## Backend

All data is coming from [Synapse](https://www.synapse.org/). We have a Python script that generates a JSON file that contains all the metadata. The application uses a ClickHouse database backend where all the metadata is stored and filtering operations are performed at the database level for improved performance and scalability.

## Data Updates

| Category             | Update Event                                      | Process                                                                         |
|----------------------|---------------------------------------------------|---------------------------------------------------------------------------------|
| Publication          | HTAN center has new publication                   | Update Publications JSON. Alex has script to generate this                      |
| Tool                 | HTAN center has new tool                          | Update Tools JSON. Add entry manually                                           |
| Data                 | New major or point data release                   | Follow steps in Update Data Files section. Dar'ya manages BigQuery tables       |
| Data Access          | CRDC-GC releases level1-2 data                    | Follow steps in Update Data Files section (particularly crdcgc_drs mapping update) |
| Viewers              | CellXGene releases single cell data               | Update cellxgene viewers JSON. Add entry manually                               |
| Viewers              | New Minerva Viewers generated                     | Adam generates the Minerva viewers. Follow steps in Update Data Files section   |

### Update Data Files

#### Update release information

Only certain metadata rows and data files on Synapse are released. We keep
track of this information in Google BigQuery. One can get the latest dump of
that using these commands (requires access to the htan-dcc google project):

```bash
bq extract --destination_format CSV released.entities_v7_0 gs://htan-release-files/entities_v7_0.csv
bq extract --destination_format CSV released.metadata_v7_0 gs://htan-release-files/metadata_v7_0.csv
bq extract --destination_format NEWLINE_DELIMITED_JSON released.cds_drs_mapping_V2 gs://htan-release-files/crdcgc_drs_mapping.json
gsutil cp gs://htan-release-files/entities_v7_0.csv data/entities_v7_0.csv
gsutil cp gs://htan-release-files/metadata_v7_0.csv data/metadata_v7_0.csv
gsutil cp gs://htan-release-files/crdcgc_drs_mapping.json packages/data-portal-commons/src/assets/crdcgc_drs_mapping.json
```

#### Pull files from Synapse and Process for ingestion

```bash
# Run the script that pulls all the HTAN metadata
# It outputs a JSON in public/syn_data.json and a JSON with links to metadata in data/syn_metadata.json
python get_syn_data.py
cd ..
# Do additional data transformations and generated the processed JSON
yarn run updateData
```

### Import processed data into Clickhouse DB

First, you need to create admin and read-only users on your clickhouse DB server.

```sql
-- create a new user with read-only access to htan_*.* (Phase 1) and htan2_*.* (Phase 2)
DROP USER IF EXISTS 'htanwebuser';
CREATE USER 'htanwebuser' IDENTIFIED BY 'YOUR_READ_ONLY_PASSWORD_HERE'
SETTINGS
    readonly = 2,
    max_execution_time = 120 CONST,
    max_memory_usage = 4000000000 CONST;

GRANT SELECT ON htan_*.* TO 'htanwebuser';
GRANT SELECT ON htan2_*.* TO 'htanwebuser';
SHOW GRANTS FOR 'htanwebuser';

-- create an admin user with write access to htan_*.* and htan2_*.* only
DROP USER IF EXISTS 'htan_admin';
CREATE USER 'htan_admin' IDENTIFIED BY 'YOUR_FAVORITE_PASSWORD_HERE';

GRANT CREATE DATABASE, SELECT, INSERT, ALTER, CREATE TABLE, DROP TABLE, CREATE VIEW, CREATE DICTIONARY ON htan_*.* TO 'htan_admin';
GRANT CREATE DATABASE, SELECT, INSERT, ALTER, CREATE TABLE, DROP TABLE, CREATE VIEW, CREATE DICTIONARY ON htan2_*.* TO 'htan_admin';

SHOW GRANTS FOR 'htan_admin';
```

The `SETTINGS` for `htanwebuser` limit each query to 120 seconds and about 4 GB
of memory, because the password for this user is visible to anyone who can
access the deployed site (see
[Configure ClickHouse credentials for the portal](#configure-clickhouse-credentials-for-the-portal)).

- Use `readonly = 2`, not `readonly = 1`. The portal sends the
  `enable_http_compression` setting with every query, and ClickHouse rejects
  such queries when `readonly = 1`.
- `CONST` is required because `readonly = 2` otherwise allows a query to
  override these limits.

To apply the same settings to an existing user:

```sql
ALTER USER 'htanwebuser' SETTINGS
    readonly = 2,
    max_execution_time = 120 CONST,
    max_memory_usage = 4000000000 CONST;
```

Then you can import data by running the node script

```bash
node build_db/main.js
```

### Configure ClickHouse credentials for the portal

The portal uses `NEXT_PUBLIC_*` environment variables so that ClickHouse
credentials are embedded in the client-side bundle at build time from your
`.env.local` (or hosting environment). The credentials are not stored in the
source code, but they are visible to anyone who can access the deployed site.

**Important:** `NEXT_PUBLIC_CLICKHOUSE_PASSWORD` is **not a secret**. It must
correspond to a tightly restricted, read-only account with the minimum
permissions required by the portal, and should ideally also be constrained by
network policy. Otherwise, these credentials are effectively public.
Copy `.env.local.example` to `.env.local` and fill in the values:

```bash
cp .env.local.example .env.local
# then edit .env.local with the correct NEXT_PUBLIC_CLICKHOUSE_HOST / NEXT_PUBLIC_CLICKHOUSE_DB / NEXT_PUBLIC_CLICKHOUSE_DB_PHASE2 / NEXT_PUBLIC_CLICKHOUSE_USER / NEXT_PUBLIC_CLICKHOUSE_PASSWORD
```

For production deployments set the following environment variables in your
hosting environment:

| Variable                           | Description                                                           |
|------------------------------------|-----------------------------------------------------------------------|
| `NEXT_PUBLIC_CLICKHOUSE_HOST`      | ClickHouse host URL (e.g. `https://host:8443`)                        |
| `NEXT_PUBLIC_CLICKHOUSE_DB`        | ClickHouse database name                                              |
| `NEXT_PUBLIC_CLICKHOUSE_DB_PHASE2` | Optional database name used only by Phase 2 Explore                   |
| `NEXT_PUBLIC_CLICKHOUSE_URL`       | Full ClickHouse URL including database (overrides HOST + DB when set) |
| `NEXT_PUBLIC_CLICKHOUSE_USER`      | ClickHouse read-only username                                         |
| `NEXT_PUBLIC_CLICKHOUSE_PASSWORD`  | ClickHouse read-only password (**required** — build fails without it) |

### Export to bucket

At the moment metadata is hosted on S3 for production. To update it:

1. gzip all the files in the metadata directory (Note that these files are not stored in the repo)
2. Remove ".gz" extension from the gzipped files so they're just csv files
3. Upload files to the s3 bucket "htanfiles/metadata" (part of schultz AWS org)
4. The file needs two meta settings:  `Content-Encloding=gzip` and `Content-Type=text/csv`

Or step 1-4 as command:

```bash
MY_AWS_PROFILE=203403084713
MY_AWS_USERNAME=htan_service_account
yarn gzipMetadata 
saml2aws login --force --session-duration=28800 -a ${MY_AWS_PROFILE} --username=${MY_AWS_USERNAME}
aws s3 cp metadata_gzip s3://sc-203403084713-pp-5kti2c6hsoc5c-bucket-qarb8wed4umr/metadata --recursive --profile=${MY_AWS_PROFILE} --content-encoding gzip --content-type=text/csv
```

## Testing

There are currently no automated tests, other than building the project, so be careful when merging to master

## Getting Started

First, make sure you have the latest processed json file:

```bash
yarn gunzip
```

Run the development server:

```bash
npm run dev
# or
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing any page. The page auto-updates as you edit the file.

## Debugging processSynapseJSON

Add `debugger;` somewhere in the code. Then run:

```bash
node --openssl-legacy-provider ./node_modules/.bin/ncc build --source-map --no-source-map-register  data/processSynapseJSON.ts
```

Followed by:

```bash
node  --inspect-brk dist/index.js
```

Now you can attach to it in e.g. VSCode

## Learn More about Next.js

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

## Deployment

The app is deployed using the [ZEIT Now Platform](https://zeit.co/import?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.
