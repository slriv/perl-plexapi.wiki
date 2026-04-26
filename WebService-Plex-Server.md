# NAME

WebService::Plex::Server - Server identity, preferences, tasks, and diagnostics

# VERSION

0.01

# SYNOPSIS

    my $server = $plex->server;

    my $id      = $server->identity;
    my $sess    = $server->sessions;
    my $history = $server->history(accountID => 1);
    my $hubs    = $server->hubs;

    $server->set_preference('LogVerbose', 1);
    $server->run_task('CleanOldBundles');
    $server->apply_updates;

# DESCRIPTION

`WebService::Plex::Server` provides access to server identity, runtime
preferences, session inspection, hubs, playback history, butler task
management, and software update control.

Obtain an instance through the `server` accessor on a [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex)
object -- do not instantiate directly.

# METHODS

## Server Information

### identity

Returns server identity information (`GET /identity`).

### capabilities

Returns the server capabilities document (`GET /`).

### preferences

Returns all current server preferences (`GET /:/prefs`).

### activities

Returns currently running server-side activities (`GET /activities`).

### sessions

Returns all active client sessions (`GET /status/sessions`).

### transcode\_sessions

Returns all active transcode sessions (`GET /transcode/sessions`).

### background\_tasks

Returns active background tasks (`GET /status/sessions/background`).

### clients

Returns currently connected client devices (`GET /clients`).

### devices

Returns all known devices associated with this server (`GET /devices`).

### agents(%args)

Returns available metadata agents (`GET /system/agents`).  Pass
`mediaType => $type` to filter by media type code.

## Configuration

### set\_preference($key, $value)

Sets a single server preference via `PUT /:/prefs`.

    $server->set_preference('LogVerbose', 1);

### create\_token(%args)

Requests a scoped token (`GET /security/token`).  Defaults to
`type => 'delegation', scope => 'all'`.

## Hubs

### hubs(%args)

Returns all home screen hubs (`GET /hubs`).

### continue\_watching

Returns items from the Continue Watching hub
(`GET /hubs/continueWatching/items`).

### promoted\_hubs(%args)

Returns promoted hubs (`GET /hubs/promoted`).

### hub\_search($query, %args)

Searches across hubs (`GET /hubs/search`).

    my $results = $server->hub_search('Breaking Bad');

## History

### history(%args)

Returns watched history (`GET /status/sessions/history/all`).
Defaults to `sort => 'viewedAt:desc'`.  Accepts optional
`accountID`, `metadataItemID`, and `librarySectionID` filters.

### delete\_history($history\_id)

Deletes a single history entry (`DELETE /status/sessions/history/$id`).

## Butler Tasks

### scheduled\_tasks

Returns the list of butler tasks and schedules (`GET /butler`).

### run\_task($task\_name)

Starts a butler task immediately (`POST /butler/$task`).

    $server->run_task('CleanOldBundles');

### stop\_task($task\_name)

Stops a running butler task (`DELETE /butler/$task`).

## Updater

### server\_logs

Returns server log data (`GET /logs`).

### check\_for\_updates

Triggers an update availability check (`GET /updater/check`).

### update\_status

Returns the current software update status (`GET /updater/status`).

### apply\_updates

Applies a downloaded update (`PUT /updater/apply`).

# DEPENDENCIES

Relies on the [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex) connection object passed at construction.
No additional CPAN modules are required beyond those declared by
[WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex).

# SEE ALSO

- [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex)
- [https://support.plex.tv/articles/butler-tasks/](https://support.plex.tv/articles/butler-tasks/)

# AUTHOR

Sam Robertson

# LICENSE AND COPYRIGHT

Copyright (C) 2026 Sam Robertson.

GNU General Public License, version 3 or later.
See [https://www.gnu.org/licenses/](https://www.gnu.org/licenses/) for details.
