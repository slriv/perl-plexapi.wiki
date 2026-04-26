# NAME

WebService::Plex::Audio - Audio library browsing: Artists, Albums, Tracks

# VERSION

0.01

# SYNOPSIS

    my $audio = $plex->audio;

    # Browse by type
    my $artists = $audio->artists(3);
    my $albums  = $audio->albums(3);
    my $alb     = $audio->albums_for($artist_key);
    my $tracks  = $audio->tracks($album_key);
    my $all     = $audio->all_tracks($artist_key);

    # Search
    my $results = $audio->search('Radiohead', mediatype => 'artist');

    # Maintenance
    $audio->analyze(12345);

# DESCRIPTION

`WebService::Plex::Audio` provides audio-specific browsing for Artists,
Albums, and Tracks.  It wraps `/library/sections` and
`/library/metadata` endpoints using Plex media type codes.

Do not instantiate directly.  Access via `$plex->audio`.

# MEDIA TYPE CONSTANTS

    WebService::Plex::Audio::TYPE_ARTIST  # 8
    WebService::Plex::Audio::TYPE_ALBUM   # 9
    WebService::Plex::Audio::TYPE_TRACK   # 10

# METHODS

## artists($section\_key, %params)

Returns all artists in a library section (`type=8`).

## albums($section\_key, %params)

Returns all albums in a library section (`type=9`).

## albums\_for($artist\_key, %params)

Returns the albums for an artist via
`/library/metadata/$artist_key/children`.

## tracks($album\_key, %params)

Returns the tracks of an album via
`/library/metadata/$album_key/children`.

## all\_tracks($artist\_key, %params)

Returns all tracks for an artist across all albums via
`/library/metadata/$artist_key/allLeaves`.

## search($query, %params)

Searches for audio content via `/hubs/search`.  Pass
`mediatype => 'artist'`, `'album'`, or `'track'` to narrow results.

## analyze($rating\_key)

Triggers media analysis via `PUT /library/metadata/$key/analyze`.

## sonically\_similar($rating\_key, %params)

Returns sonically similar audio items
(`GET /library/metadata/$key/nearest`).  Optional params:
`limit` (default 50) and `maxDistance` (0.0-1.0, default 0.25).

## sonic\_adventure($from\_key, $to\_key, %params)

Returns a list of tracks forming a sonic path from one track to another.

## station($artist\_key)

Returns the radio station for an artist
(`GET /library/metadata/$key/station`).

# DEPENDENCIES

Relies on the [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex) connection object passed at construction.
No additional CPAN modules are required beyond those declared by
[WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex).

# SEE ALSO

- [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex)
- [WebService::Plex::Library](https://metacpan.org/pod/WebService%3A%3APlex%3A%3ALibrary)
- [WebService::Plex::Video](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AVideo)

# AUTHOR

Sam Robertson

# LICENSE AND COPYRIGHT

Copyright (C) 2026 Sam Robertson.

GNU General Public License, version 3 or later.
See [https://www.gnu.org/licenses/](https://www.gnu.org/licenses/) for details.
