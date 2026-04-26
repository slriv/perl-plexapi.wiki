# NAME

WebService::Plex::Playlist - Playlist read and write operations

# VERSION

0.01

# SYNOPSIS

    my $pl = $plex->playlist;

    my $all   = $pl->all;
    my $one   = $pl->get(12345);
    my $items = $pl->items(12345);

    $pl->delete(12345);

# DESCRIPTION

`WebService::Plex::Playlist` provides access to Plex playlists: listing,
fetching, creating, updating, deleting, and managing items.

Do not instantiate directly.  Access via `$plex->playlist`.

# METHODS

## all(%params)

Returns all playlists.  Optional `%params` are forwarded as query parameters
(e.g. `playlistType => 'video'`).

## get($id)

Returns a single playlist by ID.

## items($id)

Returns the items in a playlist.

## create(%args)

Creates a new playlist.  Expected args: `title`, `type` (`audio`, `video`,
or `photo`), `smart` (`0` or `1`), and `uri`.

**Note:** The `uri` parameter uses a non-trivial server URI scheme.  See Plex
API documentation for the correct format.

## update($id, %args)

Updates a playlist.  Known accepted fields: `title`, `summary`.

## delete($id)

Deletes a playlist.

## add\_items($id, $uri)

Adds items to a playlist using the Plex server URI scheme.

## remove\_item($id, $playlist\_item\_id)

Removes a single item from a playlist by its playlist item ID (not the media
rating key).

# DEPENDENCIES

Relies on the [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex) connection object passed at construction.
No additional CPAN modules are required beyond those declared by
[WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex).

# SEE ALSO

- [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex)
- [WebService::Plex::Collection](https://metacpan.org/pod/WebService%3A%3APlex%3A%3ACollection)

# AUTHOR

Sam Robertson

# LICENSE AND COPYRIGHT

Copyright (C) 2026 Sam Robertson.

This software is released under the same terms as Perl 5 itself.
See [perlartistic](https://metacpan.org/pod/perlartistic) and [perlgpl](https://metacpan.org/pod/perlgpl) for details.
