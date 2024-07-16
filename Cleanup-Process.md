# Cleanup Process

The `cleanup.sh` script removes outdated files from the source directory based on the retention period specified in the configuration file. This process can be configured to run automatically after a successful archive or executed manually.

**Note:** The cleanup process does not remove or touch the `working` directory to avoid potential conflicts read/write conflicts in a download is in progress.

## Automatic Cleanup
If the `archive_pipeline.sh` script completes successfully and the `enable_cleanup` flag is set to `true` in the archive configuration file, the `cleanup.sh` script will be executed automatically.

### Configuration Example
In `archive_config.yml`, set `enable_cleanup` to `true`:

```yaml
enable_cleanup: true

directories:
  - source: "/path/to/source"
    destination: "/path/to/destination"
    retention_days: 30
```
If the archive process completes successfully, the cleanup script will run and remove files older than the specified 30 days in `/path/to/source` excluding `working/`.

## Manual Execution
You can also run the cleanup process manually if needed, this can be useful for testing.
```sh
./cleanup.sh -c config/archive_config.yml
```
