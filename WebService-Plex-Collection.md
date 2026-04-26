# NAME

WebService::Plex::Collection - Collection read and write operations

# VERSION

0.01

# SYNOPSIS

    my $col = $plex->collection;

    my $all   = $col->all(1);
    my $one   = $col->get(12345);
    my $items = $col->items(12345);

    $col->delete(12345);

# DESCRIPTION

`WebService::Plex::Collection` provides access to Plex collections: listing,
fetching, creating, updating, deleting, and managing collection items.

Do not instantiate directly.  Access via `$plex->collection`.

# METHODS

## all($section\_key)

Returns all collections in the library section identified by `$section_key`.

## get($rating\_key)

Returns a single collection by rating key.

## items($rating\_key)

Returns the items in a collection.

## create($section\_key, %args)

Creates a new collection.  `$section_key` is the library section ID.
Expected args: `title`, `type` (numeric media type), `smart` (`0` or `1`).

## update($rating\_key, %args)

Updates a collection.  Known accepted fields: `title`, `summary`,
`titleSort`.

## delete($rating\_key)

Deletes a collection.

## add\_items($rating\_key, @item\_rating\_keys)

Adds one or more items to a collection by their rating keys.

## remove\_items($rating\_key, @item\_rating\_keys)

Removes one or more items from a collection by their rating keys.

# DEPENDENCIES

Relies on the [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex) connection object passed at construction.
No additional CPAN modules are required beyond those declared by
[WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex).

# SEE ALSO

- [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex)
- [WebService::Plex::Playlist](https://metacpan.org/pod/WebService%3A%3APlex%3A%3APlaylist)

# AUTHOR

Sam Robertson

# LICENSE AND COPYRIGHT

Copyright (C) 2026 Sam Robertson.

This software is released under the same terms as Perl 5 itself.
See [perlartistic](https://metacpan.org/pod/perlartistic) and [perlgpl](https://metacpan.org/pod/perlgpl) for details.
