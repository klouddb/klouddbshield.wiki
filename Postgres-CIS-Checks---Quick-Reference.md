|Control |Description |Validation steps |Comments |
|---|---|---|---|
|1.2|Ensure systemd Service Files Are Enabled | Check if postgres system service is enabled | systemctl list-dependencies multi-user.target | grep -i postgres |