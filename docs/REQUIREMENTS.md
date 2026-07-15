# System Requirements

## Supported environment

- WHMCS 8.13 or WHMCS 9.0.
- PHP 8.2 or PHP 8.3.
- MySQL or MariaDB supported by the installed WHMCS release.
- PHP cURL, JSON, PDO, PDO MySQL and zlib extensions.
- Permission to activate WHMCS addon modules and create or update addon database tables.
- Outbound HTTPS access for commercial licence validation.
- A valid WHMCS Mega Menu Manager licence key.

## Scheduled synchronization

A working WHMCS automation cron is required when daily menu synchronization is enabled.

## Theme considerations

Default WHMCS themes and custom themes can use the addon, but the integration method depends on how the theme renders navigation. Themes that do not render WHMCS-native navigation may use direct output, selector mounting or Smarty placement.

## Deployment recommendation

Create a full file and database backup and test the addon on a staging installation associated with the licensed production deployment before changing live navigation.
