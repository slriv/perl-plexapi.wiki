# NAME

WebService::Plex::Alert - WebSocket notification listener for Plex Media Server events

# VERSION

0.01

# SYNOPSIS

    my $alerts = $plex->alert;

    $alerts->listen(sub {
        my ($notification) = @_;  # decoded NotificationContainer hashref
        my $type = $notification->{type};
        say "Got alert: $type";
        return 1;  # return false to stop listening
    });

# DESCRIPTION

`WebService::Plex::Alert` opens a persistent WebSocket connection to the
Plex Media Server notification endpoint and dispatches incoming events to a
user-supplied callback.

## Optional Dependency

This module requires [AnyEvent](https://metacpan.org/pod/AnyEvent) and [AnyEvent::WebSocket::Client](https://metacpan.org/pod/AnyEvent%3A%3AWebSocket%3A%3AClient), which
are not installed by default.  Install them before using `listen`:

    cpanm AnyEvent AnyEvent::WebSocket::Client

# METHODS

## listen($callback)

Connects to `/:/websockets/notifications` and blocks until the connection
closes or the callback returns a false value.

    $alerts->listen(sub {
        my ($nc) = @_;     # NotificationContainer hashref
        my $type = $nc->{type};

        # return false to disconnect
        return $type ne 'stopping';
    });

The `$nc` argument is the decoded `NotificationContainer` hash from the
server message.  Common `type` values:

- timeline

    Library item state changes.  Contains `TimelineEntry` array with `state`
    (0=created, 1=processing, 5=processed, 9=deleted) and media `type`.

- playing

    Active playback state updates.  Contains `PlaySessionStateNotification`.

- activity

    Background task progress.

- reachability

    Server reachability changes.

## ws\_url

Returns the computed WebSocket URL for the current connection.  Useful for
debugging.

# DEPENDENCIES

Runtime: [JSON::XS](https://metacpan.org/pod/JSON%3A%3AXS) (via [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex)).

Optional (required for `listen`): [AnyEvent](https://metacpan.org/pod/AnyEvent), [AnyEvent::WebSocket::Client](https://metacpan.org/pod/AnyEvent%3A%3AWebSocket%3A%3AClient).

# SEE ALSO

- [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex)
- [AnyEvent::WebSocket::Client](https://metacpan.org/pod/AnyEvent%3A%3AWebSocket%3A%3AClient)

# AUTHOR

Sam Robertson

# LICENSE AND COPYRIGHT

Copyright (C) 2026 Sam Robertson.

This software is released under the same terms as Perl 5 itself.
See [perlartistic](https://metacpan.org/pod/perlartistic) and [perlgpl](https://metacpan.org/pod/perlgpl) for details.
