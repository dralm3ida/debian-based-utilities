# Rclone Proton Drive Auto-Mount Guide

## Problem Description
When using Rclone with Proton Drive (or other remote storage), you may want to:
- Automatically mount the remote storage at system startup
- Ensure the mount persists across reboots
- Handle network disconnections gracefully
- Provide proper access permissions for users
- Optimize performance with caching

## Solution: Systemd Service Configuration

### Prerequisites
1. Rclone installed and configured with your remote
2. User added to the `fuse` group
3. Mount point directory exists and is empty

### Step-by-Step Configuration

#### 1. Create the Mount Point
```bash
# Create the mount directory (adjust path as needed)
sudo mkdir -p /path/to/local/mount

# Set proper ownership
sudo chown your_username:your_username /path/to/local/mount
```

#### 2. Create Systemd Service File
```bash
# Create and edit the service file
sudo nano /etc/systemd/system/rclone-mount.service
```

Add this content to the file (customize as needed):
```ini
[Unit]
Description=Rclone Mount Service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=your_username
ExecStart=/usr/bin/rclone mount remote_name: /path/to/local/mount \
    --vfs-cache-mode full \
    --allow-other \
    --buffer-size 32M \
    --dir-cache-time 72h \
    --drive-chunk-size 32M \
    --timeout 1h \
    --vfs-read-chunk-size 32M \
    --vfs-read-chunk-size-limit 256M
ExecStop=/bin/fusermount -u /path/to/local/mount
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

#### 3. Enable and Start the Service

```bash
# Reload systemd configuration
sudo systemctl daemon-reload

# Enable service to start at boot
sudo systemctl enable rclone-mount.service

# Start the service now
sudo systemctl start rclone-mount.service

# Verify the service status
sudo systemctl status rclone-mount.service
```

### Mount Options Explained

- **--vfs-cache-mode full**: Enables full file caching for better performance
- **--allow-other**: Permits access by users other than the owner
- **--buffer-size 32M**: Sets the memory buffer size for transfers
- **--dir-cache-time 72h**: Caches directory listings for 72 hours
- **--drive-chunk-size 32M**: Sets the upload chunk size
- **--timeout 1h**: Sets the IO idle timeout
- **--vfs-read-chunk-size**: Initial chunk size for reads
- **--vfs-read-chunk-size-limit**: Maximum chunk size for reads

### Troubleshooting

1. **Service Won't Start**
   ```bash
   # Check service logs
   journalctl -u rclone-mount.service -f
   
   # Verify rclone configuration
   rclone config show
   ```

2. **Mount Point Issues**
   ```bash
   # Check if mount point is in use
   lsof /path/to/local/mount
   
   # Force unmount if needed
   sudo fusermount -uz /path/to/local/mount
   ```

3. **Permission Problems**
   ```bash
   # Verify user is in fuse group
   groups your_username
   
   # Add user to fuse group if needed
   sudo usermod -aG fuse your_username
   ```

### Manual Operations

1. **Manual Mounting**
   ```bash
   # Mount manually for testing
   rclone mount remote_name: /path/to/local/mount --vfs-cache-mode full --allow-other
   ```

2. **Manual Unmounting**
   ```bash
   # Unmount the remote
   fusermount -u /path/to/local/mount
   ```

3. **Service Control**
   ```bash
   # Stop the service
   sudo systemctl stop rclone-mount.service
   
   # Disable auto-start
   sudo systemctl disable rclone-mount.service
   ```

### Best Practices

1. **Performance Optimization**
   - Use appropriate cache settings for your use case
   - Adjust chunk sizes based on your network speed
   - Consider using `--transfers` for parallel operations

2. **Security**
   - Use restrictive permissions on mount points
   - Consider encryption for sensitive data
   - Regularly update rclone to latest version

3. **Maintenance**
   - Monitor service logs regularly
   - Set up monitoring for mount point availability
   - Keep backup copies of service configuration

> Note: Replace `your_username` and `remote_name` with your actual username and configured remote name in rclone. Adjust paths and options according to your specific needs.
