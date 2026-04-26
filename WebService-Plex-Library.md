# NAME

WebService::Plex::Library - Library sections, metadata, search, and playback state

# VERSION

0.01

# SYNOPSIS

    my $lib = $plex->library;

    # Browse sections
    my $sections = $lib->sections;
    my $movies   = $lib->section_all(1, type => 1);

    # Metadata
    my $item     = $lib->metadata(12345);
    my $episodes = $lib->metadata_children(12345);

    # Search
    my $results  = $lib->search('Inception');

    # Playback state
    $lib->mark_played(12345);
    $lib->update_progress(12345, 60_000, 'playing');

# DESCRIPTION

`WebService::Plex::Library` provides access to library sections, item
metadata, cross-library search, library maintenance operations, and playback
state tracking.

Do not instantiate this class directly.  Obtain an instance through the
`library` accessor on a [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex) object:

    my $lib = $plex->library;

The accessor is lazily instantiated on first call and cached for the lifetime
of the parent connection.

# METHODS

## Sections

### sections

Returns all configured library sections (`/library/sections`).

### section($key)

Returns the section metadata for the library identified by `$key`.

### section\_all($key, %params)

Returns all items in the library section identified by `$key`.  Optional
`%params` are forwarded as query parameters (e.g. `type`, `sort`).

### section\_search($key, $query, %params)

Searches within a library section for `$query`.  Additional `%params` are
forwarded as query parameters.

## Discovery

### recently\_added

Returns recently added items across all libraries
(`/library/recentlyAdded`).

### on\_deck

Returns the On Deck list (`/library/onDeck`).

### search($query, %params)

Cross-library hub search (`/hubs/search`).

## Metadata

### metadata($rating\_key)

Returns metadata for a single item identified by its rating key.

### metadata\_children($rating\_key)

Returns the direct children of `$rating_key` (e.g. episodes of a season,
tracks of an album).

## Maintenance

### refresh\_section($key)

Triggers a metadata refresh for a library section.

### refresh\_metadata($rating\_key)

Triggers a metadata refresh for a single item.

### empty\_trash($key)

Empties the trash for a library section.

## Playback State

### mark\_played($rating\_key)

Marks an item as played.

### mark\_unplayed($rating\_key)

Marks an item as unplayed.

### update\_progress($rating\_key, $time\_ms, $state)

Updates the playback position for `$rating_key` to `$time_ms` milliseconds.
`$state` defaults to `'stopped'`; valid values are `'playing'`,
`'paused'`, and `'stopped'`.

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
