# Systemd
## List all services
> systemctl --type=service

## Status
> systemctl status <service_name>

## Stop and start
> systemctl stop <service_name>
> systemctl start <service_name>
> systemctl restart <service_name>

## Disable and enable
> systemctl disable <service_name>
> systemctl enable <service_name>

## Logs
> journalctl -u <service_name>
