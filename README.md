# buildpack-heroku-duckdb

A Heroku buildpack that installs the [DuckDB](https://duckdb.org/) CLI.

## What it does

This buildpack installs the [DuckDB CLI](https://duckdb.org/docs/installation/) (v1.4.2 by default) to `/app/bin/duckdb` during the Heroku build process. It uses the official DuckDB installer which automatically detects your platform.

## Usage

### Adding the buildpack to a new app

```bash
heroku create myapp --buildpack https://github.com/fabrikatorio/buildpack-heroku-duckdb
```

### Adding the buildpack to an existing app

```bash
heroku buildpacks:add https://github.com/fabrikatorio/buildpack-heroku-duckdb -a myapp
```

### Using with multiple buildpacks

If you need DuckDB alongside another language runtime (e.g., Python, Node.js), add this buildpack in addition to your primary buildpack:

```bash
heroku buildpacks:add --index 1 https://github.com/fabrikatorio/buildpack-heroku-duckdb -a myapp
```

### Verifying installation

After deploying, you can verify DuckDB is installed:

```bash
heroku run duckdb --version -a myapp
```

### Pinning a specific version

By default, the buildpack installs DuckDB v1.4.2. To use a different version, set the `DUCKDB_VERSION` config var:

```bash
heroku config:set DUCKDB_VERSION=1.1.0 -a myapp
```

Then trigger a new build by deploying again.

## Using DuckDB

Once installed, the `duckdb` CLI is available in your app's PATH. You can use it to:

- Query CSV, Parquet, and JSON files directly
- Create in-memory or persistent databases
- Run SQL queries from your application

Example from a Heroku one-off dyno:

```bash
heroku run bash -a myapp
$ duckdb
Enter ".help" for usage hints.
Connected to a transient in-memory database.
D SELECT 'Hello from DuckDB on Heroku!' as message;
```

## License

MIT