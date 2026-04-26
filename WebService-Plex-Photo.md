# NAME

WebService::Plex::Photo - Plex photo library browsing and transcoding

# VERSION

0.01

# SYNOPSIS

    my $photo = $plex->photo;

    my $albums = $photo->albums(4);
    my $photos = $photo->photos($album_key);
    my $clips  = $photo->clips($album_key);

    $photo->transcode(url => $image_url, maxWidth => 400);

# DESCRIPTION

`WebService::Plex::Photo` provides access to Plex photo library sections
(album browsing, photo listing, clip listing) and the photo transcoding
endpoint.

Photo sections use Plex media type codes: `13` for photo albums,
`14` for individual photos.

# METHODS

## albums($section\_key, %params)

Returns photo albums in a library section (type=13).

## album($rating\_key)

Returns a single photo album by rating key.

## photos($album\_key, %params)

Returns photos inside an album.

## clips($album\_key, %params)

Returns video clips inside an album (type=12).

## search($section\_key, $query, %params)

Searches for photo albums within a section.

## recently\_added($section\_key, %params)

Returns recently added photos in a section.

## transcode(%params)

Transcodes/resizes a photo via `GET /photo/:/transcode`.  Common params:
`url`, `maxWidth`, `maxHeight`, `quality`.

# DEPENDENCIES

Relies on the [WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex) connection object passed at construction.

# SEE ALSO

[WebService::Plex](https://metacpan.org/pod/WebService%3A%3APlex), [WebService::Plex::Library](https://metacpan.org/pod/WebService%3A%3APlex%3A%3ALibrary)

# AUTHOR

Sam Robertson

# LICENSE AND COPYRIGHT

Copyright (C) 2026 Sam Robertson.

GNU General Public License, version 3 or later.
See [https://www.gnu.org/licenses/](https://www.gnu.org/licenses/) for details.
