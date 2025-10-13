```

#!/bin/bash

# Exit immediately if a command exits with a non-zero status
set -e

# 1. Remove existing ESET installation (if any)
echo "Removing existing ESET installation (if present)..."
sudo apt remove --purge ees -y

# 2. Define installer URL
INSTALLER_URL="https://download.liveinstaller.eset.systems/c8168b4b-98bb-4e3f-7a68-5fbe106fdd44/epi_lin_live_installer.sh"
INSTALLER_NAME="epi_lin_live_installer.sh"

# 3. Download the installer
echo "Downloading ESET installer..."
wget -O "$INSTALLER_NAME" "$INSTALLER_URL"

# 4. Make installer executable
chmod +x "$INSTALLER_NAME"

# 5. Run the installer
echo "Running ESET installer..."
./"$INSTALLER_NAME"
```