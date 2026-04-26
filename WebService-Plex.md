# NAME

WebService::Plex - Perl client for the Plex Media Server HTTP API

# VERSION

0.01

# SYNOPSIS

    use v5.42;
    use WebService::Plex;

    my $plex = WebService::Plex->new(
        baseurl => 'http://localhost:32400',
        token   => $ENV{PLEX_TOKEN},
    );

    # Server management via submodule accessor
    my $sessions = $plex->server->sessions;
    $plex->server->run_task('CleanOldBundles');

    # Library browsing
    my $sections = $plex->library->sections;
    my $movies   = $plex->library->section_all(1, type => 1);

    # Playback state
    $plex->library->mark_played(12345);
    $plex->library->update_progress(12345, 60_000, 'playing');

# DESCRIPTION

`WebService::Plex` is a thin Perl wrapper around the Plex Media Server HTTP
API.  Each method issues the appropriate HTTP request and returns the decoded
JSON response as a plain Perl data structure.  Methods croak on HTTP errors or
JSON parse failures.

Requires Perl v5.42 or later.  The distribution uses the native `class`
object system, named-parameter constructors, and `builtin::true`/false
throughout.

# CONSTRUCTOR

## new(%args)

    my $plex = WebService::Plex->new(
        baseurl => 'http://192.168.1.10:32400',
        token   => 'xxxxxxxxxxxxxxxxxxxx',
        timeout => 60,
    );

Creates and returns a new client instance.

- baseurl (required)

    Base URL of the Plex Media Server, e.g. `http://localhost:32400`.  No
    trailing slash.

- token (optional, default '')

    Plex authentication token, passed as the `X-Plex-Token` header on every
    request.  May be omitted or left empty when connecting to an unclaimed local
    server (e.g. a Docker test instance that has not been linked to a plex.tv
    account).

- timeout (optional, default 30)

    HTTP request timeout in seconds.

# SUBMODULES

Logical groups of API methods are accessed through lazy submodule accessors.
Each accessor instantiates its submodule on first call and caches it
thereafter.

## server

Returns a [WebService::Plex::Server](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AServer) instance covering identity, preferences,
active sessions, butler tasks, and server diagnostics.

    $plex->server->sessions;
    $plex->server->set_preference('LogVerbose', 1);
    $plex->server->run_task('RefreshPeriodicMetadata');

## library

Returns a [WebService::Plex::Library](https://metacpan.org/pod/WebService%3A%3APlex%3A%3ALibrary) instance covering library sections,
metadata, search, maintenance, and playback state.

    $plex->library->sections;
    $plex->library->section_all(1, type => 1);
    $plex->library->mark_played(12345);

## playlist

Returns a [WebService::Plex::Playlist](https://metacpan.org/pod/WebService%3A%3APlex%3A%3APlaylist) instance for listing, fetching,
creating, updating, and managing playlist items.

    $plex->playlist->all;
    $plex->playlist->items(12345);
    $plex->playlist->delete(12345);

## collection

Returns a [WebService::Plex::Collection](https://metacpan.org/pod/WebService%3A%3APlex%3A%3ACollection) instance for listing, fetching,
creating, updating, and managing collection items.

    $plex->collection->all(1);
    $plex->collection->items(12345);
    $plex->collection->delete(12345);

## video

Returns a [WebService::Plex::Video](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AVideo) instance for browsing Movies, Shows,
Seasons, and Episodes.

    $plex->video->movies(1);
    $plex->video->seasons($show_key);
    $plex->video->search('Breaking Bad', mediatype => 'show');

## audio

Returns a [WebService::Plex::Audio](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AAudio) instance for browsing Artists, Albums,
and Tracks.

    $plex->audio->artists(3);
    $plex->audio->tracks($album_key);
    $plex->audio->search('Radiohead', mediatype => 'artist');

## myplex

Returns a [WebService::Plex::MyPlex](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AMyPlex) instance for plex.tv account info,
home users, and watchlist management.

    $plex->myplex->account;
    $plex->myplex->watchlist;
    $plex->myplex->add_to_watchlist(12345);

## alert

Returns a [WebService::Plex::Alert](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AAlert) instance for listening to real-time
server notifications via WebSocket.  Requires [AnyEvent](https://metacpan.org/pod/AnyEvent) and
[AnyEvent::WebSocket::Client](https://metacpan.org/pod/AnyEvent%3A%3AWebSocket%3A%3AClient) to be installed.

    $plex->alert->listen(sub {
        my ($notification) = @_;
        say $notification->{type};
        return 1;
    });

## client($client\_url)

Returns a new [WebService::Plex::Client](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AClient) instance targeting the Plex client
at `$client_url` (e.g. `http://192.168.1.50:32433`).  A new instance is
returned on every call since each client device has a distinct URL.

    my $c = $plex->client('http://192.168.1.50:32433');
    $c->play;
    $c->set_volume(80);

## download\_queue

Returns a [WebService::Plex::DownloadQueue](https://metacpan.org/pod/WebService%3A%3APlex%3A%3ADownloadQueue) instance for creating and
managing Plex download queues and queue items.

    $plex->download_queue->create(name => 'My Downloads');
    $plex->download_queue->items($queue_id);

## play\_queue

Returns a [WebService::Plex::PlayQueue](https://metacpan.org/pod/WebService%3A%3APlex%3A%3APlayQueue) instance for managing play queue
state and queue item operations.

    $plex->play_queue->items($queue_id);
    $plex->play_queue->shuffle($queue_id);

## photo

Returns a [WebService::Plex::Photo](https://metacpan.org/pod/WebService%3A%3APlex%3A%3APhoto) instance for photo transcoding and image
helper requests.

    $plex->photo->transcode(url => $image_url, maxWidth => 400);

## services

Returns a [WebService::Plex::Services](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AServices) instance for Plex service endpoints
such as ultrablur.

    $plex->services->ultrablur_colors(format => 'json');

## livetv

Returns a [WebService::Plex::LiveTV](https://metacpan.org/pod/WebService%3A%3APlex%3A%3ALiveTV) instance for Live TV DVR, EPG, and
session access.

    $plex->livetv->dvrs(limit => 10);
    $plex->livetv->sessions(state => 'active');

# DEPENDENCIES

- [Carp](https://metacpan.org/pod/Carp)
- [HTTP::Request](https://metacpan.org/pod/HTTP%3A%3ARequest)
- [JSON::XS](https://metacpan.org/pod/JSON%3A%3AXS)
- [LWP::UserAgent](https://metacpan.org/pod/LWP%3A%3AUserAgent)
- [URI::Escape](https://metacpan.org/pod/URI%3A%3AEscape)

Requires Perl v5.42.0 or later for native `class`, `field`, and `method`
support.

# SEE ALSO

- [WebService::Plex::Server](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AServer)
- [WebService::Plex::Library](https://metacpan.org/pod/WebService%3A%3APlex%3A%3ALibrary)
- [WebService::Plex::Playlist](https://metacpan.org/pod/WebService%3A%3APlex%3A%3APlaylist)
- [WebService::Plex::Collection](https://metacpan.org/pod/WebService%3A%3APlex%3A%3ACollection)
- [WebService::Plex::Video](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AVideo)
- [WebService::Plex::Audio](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AAudio)
- [WebService::Plex::MyPlex](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AMyPlex)
- [WebService::Plex::Client](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AClient)
- [WebService::Plex::DownloadQueue](https://metacpan.org/pod/WebService%3A%3APlex%3A%3ADownloadQueue)
- [WebService::Plex::PlayQueue](https://metacpan.org/pod/WebService%3A%3APlex%3A%3APlayQueue)
- [WebService::Plex::Photo](https://metacpan.org/pod/WebService%3A%3APlex%3A%3APhoto)
- [WebService::Plex::Services](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AServices)
- [WebService::Plex::LiveTV](https://metacpan.org/pod/WebService%3A%3APlex%3A%3ALiveTV)
- [WebService::Plex::Alert](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AAlert)

# AUTHOR

Sam Robertson

# LICENSE AND COPYRIGHT

Copyright (C) 2026 Sam Robertson.

This software is free software; you can redistribute it and/or modify it
under the terms of the GNU General Public License as published by the Free
Software Foundation, either version 3 of the License, or (at your option)
any later version.  See [https://www.gnu.org/licenses/](https://www.gnu.org/licenses/) for details.
