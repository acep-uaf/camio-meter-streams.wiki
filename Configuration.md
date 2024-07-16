# Configuration

## General Configuration Steps
1. Navigate to the `config` directory and copy the example configuration file to a new file:

    ```bash
    cd config
    cp config.yml.example config.yml
    cp archive_config.yml.example archive_config.yml
    ```

2. **Update** the configuration files with the necessary details:
    - **`config.yml`**: Add the FTP server credentials and meter configuration data.
    - **`archive_config.yml`**: Add the source and destination directories and other relevant details.

3. Secure the configuration files so that only the owner can read and write:

    ```bash
    chmod 600 config.yml
    chmod 600 archive_config.yml
    ```
### Data Pipeline (download) Configuration File

```yaml
# ==============================================================================
# Configuration File for SEL735 Event Data Collection
# Contains settings for application, download location, credentials, and meters.
# ==============================================================================

# General settings for the application
application:
  name: "Event Data Collection"
  version: ""  # Version number of the application

# Default download directory (overridden by -d/--download_dir flag if specified)
download_directory: ""

# Configuration settings
location: ""    # Geographic location of the data collection
data_type: ""   # Type of data being collected

# bytes/s, 0 means unlimited, Suffixes are supported, e.g. 100K means 102400.
bandwidth_limit: "0"

# Optional, leave empty to download all available
max_age_days: 

# Default FTP credentials (overridden by meter-specific credentials)
credentials:
  username: ""  # Default FTP username
  password: ""  # Default FTP password

# Meter configurations with optional username/password overrides
meters:
  # Meter 1
  - ip: ""       # IP address of the meter
    id: ""       # Unique identifier for the meter
    type: ""     # Type of the meter (e.g., "SEL735")
    credentials:
      username: ""  # Optional FTP username override for this meter
      password: ""  # Optional FTP password override for this meter

```

### Archive Configuration File
Configures file archiving from multiple local sources to their respective remote destinations.

```yaml
# ==============================================================================
# Archive Configuration File
# Configures file archiving from multiple local sources to their respective remote destinations.
# ==============================================================================
# Hostname or IP address of the destination server
host: ""
credentials:
  user: ""
  ssh_key_path: ""

# Optional bandwidth limit in Kb/s
bandwidth_limit: ""

# Enable or disable cleanup process
enable_cleanup: true

directories:
  - source: ""
    destination: ""
    retention_days:

  - source: ""
    destination: ""
    retention_days: 
```
