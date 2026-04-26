# NAME

WebService::Plex::Library - Library sections, metadata, search, and playback state

# VERSION

0.01

# SYNOPSIS

    my $lib = $plex->library;

    my $sections = $lib->sections;
    my $movies   = $lib->section_all(1, type => 1);
    my $item     = $lib->metadata(12345);
    my $hubs     = $lib->section_hubs(1);
    my $chars    = $lib->first_character(1);
    my $hist     = $lib->history(accountID => 1);

    $lib->mark_played(12345);
    $lib->clean_bundles;
    $lib->optimize;

# DESCRIPTION

`WebService::Plex::Library` provides access to library sections, item
metadata, hubs, history, cross-library search, maintenance operations,
and playback state tracking.

Obtain an instance through the `library` accessor on a [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex)
object -- do not instantiate directly.

# METHODS

## Sections

### sections

Returns all library sections (`GET /library/sections`).

### section($key)

Returns a single section by key.

### section\_all($key, %params)

Returns all items in the section.  `%params` forwarded as query parameters
(e.g. `type`, `sort`).

### section\_search($key, $query, %params)

Searches within a section.

### first\_character($key)

Returns the first-character index for a section
(`GET /library/sections/$key/firstCharacters`).

### tags($type)

Returns available tag values for a given type code
(`GET /library/tags?type=$type`).

## Discovery

### recently\_added

Returns recently added items (`GET /library/recentlyAdded`).

### on\_deck

Returns the On Deck list (`GET /library/onDeck`).

### search($query, %params)

Cross-library hub search (`GET /hubs/search`).

### continue\_watching

Returns items from the Continue Watching hub
(`GET /hubs/continueWatching/items`).

## Hubs

### hubs(%params)

Returns all home screen hubs (`GET /hubs`).

### section\_hubs($key, %params)

Returns hubs for a specific library section
(`GET /hubs/sections/$key`).

### metadata\_hubs($rating\_key, %params)

Returns hubs related to a metadata item
(`GET /hubs/metadata/$rating_key`).

### related\_hubs($rating\_key, %params)

Returns related-content hubs for a metadata item
(`GET /hubs/metadata/$rating_key/related`).

### postplay\_hubs($rating\_key, %params)

Returns post-play hubs for a metadata item
(`GET /hubs/metadata/$rating_key/postplay`).

## Metadata

### metadata($rating\_key)

Returns metadata for a single item.

### metadata\_children($rating\_key)

Returns direct children of an item (episodes, tracks, etc.).

### metadata\_related($rating\_key)

Returns related items for a metadata item.

## History

### history(%params)

Returns watched history (`GET /status/sessions/history/all`).
Defaults to `sort => 'viewedAt:desc'`.  Accepts optional
`accountID`, `metadataItemID`, `librarySectionID` filters.

## Maintenance

### refresh\_section($key)

Triggers a metadata refresh for a section.

### refresh\_metadata($rating\_key)

Triggers a metadata refresh for a single item.

### empty\_trash($key)

Empties the trash for a section.

### clean\_bundles

Cleans up orphaned metadata bundles (`PUT /library/clean/bundles`).

### optimize

Optimizes the media database (`PUT /library/optimize`).

## Playback State

### mark\_played($rating\_key)

Marks an item as played.

### mark\_unplayed($rating\_key)

Marks an item as unplayed.

### update\_progress($rating\_key, $time\_ms, $state)

Updates the playback position to `$time_ms` milliseconds.
`$state` defaults to `'stopped'`.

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
