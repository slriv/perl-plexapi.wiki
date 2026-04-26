# NAME

WebService::Plex::Video - Video library browsing: Movies, Shows, Seasons, Episodes

# VERSION

0.01

# SYNOPSIS

    my $video = $plex->video;

    # Browse by type
    my $movies   = $video->movies(1);
    my $shows    = $video->shows(1);
    my $seasons  = $video->seasons($show_key);
    my $episodes = $video->episodes($season_key);
    my $all_eps  = $video->all_episodes($show_key);

    # Search
    my $results = $video->search('Breaking Bad', mediatype => 'show');

    # Maintenance
    $video->analyze(12345);

# DESCRIPTION

`WebService::Plex::Video` provides video-specific browsing for Movies, Shows,
Seasons, and Episodes.  It wraps `/library/sections` and
`/library/metadata` endpoints using Plex media type codes.

Do not instantiate directly.  Access via `$plex->video`.

# MEDIA TYPE CONSTANTS

The following constants are exported for use as `type` query parameters in
other API calls:

    WebService::Plex::Video::TYPE_MOVIE    # 1
    WebService::Plex::Video::TYPE_SHOW     # 2
    WebService::Plex::Video::TYPE_SEASON   # 3
    WebService::Plex::Video::TYPE_EPISODE  # 4
    WebService::Plex::Video::TYPE_CLIP     # 12

# METHODS

## movies($section\_key, %params)

Returns all movies in a library section (`type=1`).  Optional `%params`
are forwarded as additional query parameters (e.g. `sort`, `unwatched`).

## shows($section\_key, %params)

Returns all shows in a library section (`type=2`).

## seasons($show\_key, %params)

Returns the seasons of a show via `/library/metadata/$show_key/children`.

## episodes($season\_key, %params)

Returns the episodes of a season via
`/library/metadata/$season_key/children`.

## all\_episodes($show\_key, %params)

Returns all episodes of a show across all seasons via
`/library/metadata/$show_key/allLeaves`.

## search($query, %params)

Searches for video content via `/hubs/search`.  Pass
`mediatype => 'movie'`, `'show'`, or `'episode'` to narrow results.

## analyze($rating\_key)

Triggers media analysis (stream detection) via
`PUT /library/metadata/$key/analyze`.

## optimize($rating\_key, %params)

Creates an optimized version of the video
(`PUT /library/metadata/$key/optimize`).

## search\_subtitles($rating\_key, %params)

Searches for on-demand subtitles.  Defaults: `language => 'en'`,
`hearingImpaired => 0`, `forced => 0`.

## download\_subtitle($rating\_key, $subtitle\_key)

Downloads a subtitle found via `search_subtitles`.

## remove\_subtitle($subtitle\_stream\_key)

Removes an uploaded or downloaded subtitle by its stream key.

# DEPENDENCIES

Relies on the [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex) connection object passed at construction.
No additional CPAN modules are required beyond those declared by
[WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex).

# SEE ALSO

- [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex)
- [WebService::Plex::Library](https://metacpan.org/pod/WebService%3A%3APlex%3A%3ALibrary)
- [WebService::Plex::Audio](https://metacpan.org/pod/WebService%3A%3APlex%3A%3AAudio)

# AUTHOR

Sam Robertson

# LICENSE AND COPYRIGHT

Copyright (C) 2026 Sam Robertson.

GNU General Public License, version 3 or later.
See [https://www.gnu.org/licenses/](https://www.gnu.org/licenses/) for details.
