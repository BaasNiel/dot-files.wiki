## Restore/Create DB
1. Create a digilex role in Postgres:
    ```
    CREATE ROLE digilex LOGIN
      ENCRYPTED PASSWORD 'md5eb3794038fbc3bd9fa21c6c9301caa70'
      NOSUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION;
    ```
    At the moment I have no idea what that password actually is ¯\\_(ツ)_/¯

2. This command will drop any open connections, drop the digilex db, recreate it and set the search paths: 
    ```
    select pg_terminate_backend(pg_stat_activity.pid) from pg_stat_activity where pg_stat_activity.datname = 
    'digilex' and pid <> pg_backend_pid(); 
    drop database if exists digilex; 
    create database digilex; 
    alter database digilex owner to digilex; 
    alter database digilex set search_path = digilex,digilex_sec,digilex_auth,public;
    ```

3. Enable/install the postgis extension: `create extension postgis;`

4. Run the import from an existing dump: `psql -U postgres -f path/to/file.dump` -d dbname`

Note: If your db is compressed, a good command line tool on macOS is p7zip: `brew install p7zip`. Extract with `7z x archive.7z`