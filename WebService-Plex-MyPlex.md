# NAME

WebService::Plex::MyPlex - plex.tv account, home users, and watchlist

# VERSION

0.01

# SYNOPSIS

    my $my = $plex->myplex;

    # Account
    my $acct  = $my->account;
    my $token = $my->claim_token;

    # Home users
    my $users = $my->home_users;
    $my->switch_home_user($user_id);

    # Watchlist
    my $wl = $my->watchlist;
    $my->add_to_watchlist(12345);
    $my->remove_from_watchlist(12345);

# DESCRIPTION

`WebService::Plex::MyPlex` provides access to the `plex.tv` cloud API for
account information, home user management, and watchlist operations.

All methods use absolute URLs targeting `https://plex.tv` or
`https://discover.provider.plex.tv` rather than the local Plex Media Server.
Authentication uses the same `X-Plex-Token` that was provided to the parent
[WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex) connection.

Do not instantiate directly.  Access via `$plex->myplex`.

# METHODS

## Account

### account

Returns the authenticated account profile from `/api/v2/user`.

### ping

Refreshes the authentication token via `/api/v2/ping`.

### claim\_token

Returns a one-time server claim token from `/api/claim/token.json`.

### webhooks

Returns configured webhooks from `/api/v2/user/webhooks`.

## Home Users

### home\_users

Returns the list of home users (`/api/home/users`).

### switch\_home\_user($user\_id)

Switches the active session to the specified home user
(`POST /api/home/users/$id/switch`).

## Watchlist

### watchlist($filter, %params)

Returns watchlist items from `discover.provider.plex.tv`.  `$filter`
defaults to `'all'`; other values are `'unwatched'` and `'watched'`.

### add\_to\_watchlist($rating\_key)

Adds an item to the watchlist by rating key.

### remove\_from\_watchlist($rating\_key)

Removes an item from the watchlist by rating key.

## Users and Friends

### users

Returns all users associated with the account (`GET /api/users/`).

## Devices and Resources

### devices

Returns all devices linked to the account
(`GET https://plex.tv/devices.xml`).

### resources

Returns all resources (servers, clients) accessible to the account
(`GET /api/v2/resources`).

## Webhook Management

### add\_webhook($url)

Adds a webhook URL (`POST /api/v2/user/webhooks`).

### delete\_webhook($url)

Removes a webhook URL.

### set\_webhooks(@urls)

Replaces all webhooks with the provided list.

## Geo / Network

### public\_ip

Returns the public IP address of the client (`GET /:/ip`).

### geoip($ip\_address)

Returns geolocation data for an IP address
(`GET /api/v2/geoip`).

## Server Sharing

Server sharing requires the server `machineIdentifier` and section IDs
from server discovery.  Not yet implemented.

# DEPENDENCIES

Relies on the [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex) connection object passed at construction.
No additional CPAN modules are required beyond those declared by
[WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex).

# SEE ALSO

- [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex)
- [WebService::Plex::Server](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AServer)

# AUTHOR

Sam Robertson

# LICENSE AND COPYRIGHT

Copyright (C) 2026 Sam Robertson.

GNU General Public License, version 3 or later.
See [https://www.gnu.org/licenses/](https://www.gnu.org/licenses/) for details.
