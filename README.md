# Puppet-phpList

## Overview

The phplist module let you install and configure instances of phpList via Puppet

## Compatibility

This module was only tested on CentOS 7 with with Puppet 3.8 (future parser).

## Sending through an SMTP server

By default phpList sends with the PHP `mail()` function (the local MTA).
To send through an SMTP server instead, set the `smtp_*` parameters on the
`phplist` class (or per instance in `phplist::instances`):

| Parameter       | Description                                              | Default |
|-----------------|----------------------------------------------------------|---------|
| `smtp_host`     | SMTP server hostname; empty means use PHP `mail()`       | `''`    |
| `smtp_port`     | SMTP port                                                | `''` (PHPMailer default 25) |
| `smtp_user`     | Username; enables SMTP authentication when set           | `''`    |
| `smtp_password` | Password (or API key)                                    | `''`    |
| `smtp_secure`   | `ssl` (implicit TLS, e.g. port 465), `tls` (STARTTLS) or `''` | `''` |
| `smtp_timeout`  | SMTP connection timeout in seconds                       | `''` (phpList default 5) |

Example with Hiera (Resend):

```yaml
phplist::smtp_host: smtp.resend.com
phplist::smtp_port: 465
phplist::smtp_secure: ssl
phplist::smtp_user: resend
phplist::smtp_password: re_xxxxxxxx
phplist::smtp_timeout: 10
```

Note: with PHP < 5.6, PHPMailer can only negotiate TLS 1.0 for STARTTLS
(`tls`). Servers that require TLS 1.2, such as Resend, then only work with
`ssl` on port 465.

## Throttling the mail queue

SMTP providers often limit how many messages per second you may send.
Without these parameters phpList sends batches of 1000 messages per
30 seconds as fast as it can.

| Parameter                | phpList setting          | Description                                       |
|--------------------------|--------------------------|---------------------------------------------------|
| `mailqueue_batch_size`   | `MAILQUEUE_BATCH_SIZE`   | Maximum number of messages per batch period       |
| `mailqueue_batch_period` | `MAILQUEUE_BATCH_PERIOD` | Length of a batch period in seconds               |
| `mailqueue_throttle`     | `MAILQUEUE_THROTTLE`     | Seconds to wait between messages                  |
| `mailqueue_autothrottle` | `MAILQUEUE_AUTOTHROTTLE` | `1` (or `true`) spreads a batch over the period   |

All default to `''`, which leaves phpList's own default in place.

Example for a limit of 10 messages per second (8 per second, evenly spread):

```yaml
phplist::mailqueue_batch_size: 240
phplist::mailqueue_batch_period: 30
phplist::mailqueue_autothrottle: 1
```
