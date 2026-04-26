# NAME

WebService::Plex::Server - Server identity, preferences, tasks, and diagnostics

# VERSION

0.01

# SYNOPSIS

    my $server = $plex->server;

    # Server information
    my $id   = $server->identity;
    my $sess = $server->sessions;

    # Configuration
    $server->set_preference('LogVerbose', 1);

    # Butler maintenance tasks
    my $tasks = $server->scheduled_tasks;
    $server->run_task('CleanOldBundles');

    # Diagnostics
    $server->check_for_updates;

# DESCRIPTION

`WebService::Plex::Server` provides access to server identity, runtime
preferences, active session inspection, butler maintenance task management,
and server diagnostics.

Do not instantiate this class directly.  Obtain an instance through the
`server` accessor on a [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex) object:

    my $server = $plex->server;

The accessor is lazily instantiated on first call and cached for the lifetime
of the parent connection.

# METHODS

## Server Information

### identity

Returns server identity information (`/identity`).

### capabilities

Returns the server capabilities document (`/`).

### preferences

Returns all current server preferences (`/:/prefs`).

### activities

Returns currently running server-side activities (`/activities`).

### sessions

Returns all active client sessions (`/status/sessions`).

### transcode\_sessions

Returns all active transcode sessions (`/transcode/sessions`).

### clients

Returns currently connected client devices (`/clients`).

### devices

Returns all known devices associated with this server (`/devices`).

## Configuration

### set\_preference($key, $value)

Sets a single server preference via `PUT /:/prefs`.

    $server->set_preference('LogVerbose', 1);
    $server->set_preference('FriendlyName', 'My Plex');

### create\_token(%args)

Requests a scoped token from `/security/token`.

- type

    Token type.  Defaults to `'delegation'`.

- scope

    Token scope.  Defaults to `'all'`.

Returns the token response as a hash reference.

## Butler Tasks

Butler tasks are scheduled server maintenance operations such as database
vacuuming, artwork scanning, and media analysis.  Task names are
case-sensitive strings as returned by ["scheduled\_tasks"](#scheduled_tasks).

### scheduled\_tasks

Returns the list of configured butler tasks and their schedules
(`/butler`).

### run\_task($task\_name)

Starts the named butler task immediately.

    $server->run_task('CleanOldBundles');
    $server->run_task('RefreshPeriodicMetadata');

### stop\_task($task\_name)

Stops the named butler task if it is currently running.

## Diagnostics

### server\_logs

Returns server log data (`/logs`).

### check\_for\_updates

Triggers an update availability check (`/updater/check`).

### update\_status

Returns the current software update status (`/updater/status`).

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

This software is released under the same terms as Perl 5 itself.
See [perlartistic](https://metacpan.org/pod/perlartistic) and [perlgpl](https://metacpan.org/pod/perlgpl) for details.
