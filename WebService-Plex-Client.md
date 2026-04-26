# NAME

WebService::Plex::Client - Remote playback and navigation control for Plex clients

# VERSION

0.01

# SYNOPSIS

    my $client = WebService::Plex::Client->new(
        plex       => $plex,
        client_url => 'http://192.168.1.50:32433',
    );

    $client->play;
    $client->pause;
    $client->seek(120_000);     # seek to 2 minutes
    $client->set_volume(75);

    # Navigation
    $client->nav_home;
    $client->nav_select;
    $client->nav_back;

# DESCRIPTION

`WebService::Plex::Client` provides remote playback and UI navigation
control for a specific Plex client device.

Unlike other submodules, `WebService::Plex::Client` targets the client
device's own HTTP endpoint (`client_url`) rather than the Plex Media Server.
Responses from the client are XML; they are returned as raw strings.

Each command automatically increments an internal `commandID` counter, which
Plex clients use to sequence and deduplicate requests.

# CONSTRUCTOR

## new(%args)

    my $client = WebService::Plex::Client->new(
        plex       => $plex,
        client_url => 'http://192.168.1.50:32433',
    );

- plex (required)

    A [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex) connection object, used for its token and HTTP stack.

- client\_url (required)

    Base URL of the target Plex client, including port (typically `32433`).

# METHODS

## Playback

### play

Resumes or starts playback.

### pause

Pauses playback.

### stop

Stops playback.

### seek($offset\_ms)

Seeks to `$offset_ms` milliseconds from the start.

### skip\_next

Skips to the next item in the queue.

### skip\_prev

Skips to the previous item in the queue.

### set\_volume($level)

Sets the volume to `$level` (0-100).

## Navigation

### nav\_up, nav\_down, nav\_left, nav\_right

Directional navigation.

### nav\_select

Confirms the current selection.

### nav\_back

Returns to the previous screen.

### nav\_home

Returns to the home screen.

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

This software is released under the same terms as Perl 5 itself.
See [perlartistic](https://metacpan.org/pod/perlartistic) and [perlgpl](https://metacpan.org/pod/perlgpl) for details.
