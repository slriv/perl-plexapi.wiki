# WebService::Plex

Perl 5.42+ client for the [Plex Media Server HTTP API](https://github.com/LukeHagar/plex-api-spec).

- **Source**: [github.com/slriv/perl-plexapi](https://github.com/slriv/perl-plexapi)
- **Requires**: Perl v5.42+

## Quick Start

```perl
use v5.42;
use WebService::Plex;

my $plex = WebService::Plex->new(
    baseurl => 'http://localhost:32400',
    token   => $ENV{PLEX_TOKEN},   # optional for unclaimed local servers
);

my $sessions = $plex->server->sessions;
my $movies   = $plex->video->movies(1);
my $albums   = $plex->audio->albums_for($artist_key);

$plex->library->mark_played(12345);
$plex->library->update_progress(12345, 60_000, 'playing');

my $client = $plex->client('http://192.168.1.50:32433');
$client->play;

$plex->alert->listen(sub { my ($n) = @_; say $n->{type}; return 1 });
```

## Modules

| Module | Description |
|--------|-------------|
| [[WebService-Plex]] | Connection object, HTTP layer, submodule accessors |
| [[WebService-Plex-Server]] | Server identity, preferences, sessions, butler tasks, diagnostics |
| [[WebService-Plex-Library]] | Sections, metadata, search, maintenance, playback state |
| [[WebService-Plex-Video]] | Movies, shows, seasons, episodes (type codes: 1–4, 12) |
| [[WebService-Plex-Audio]] | Artists, albums, tracks (type codes: 8–10) |
| [[WebService-Plex-Playlist]] | Playlist CRUD and item management |
| [[WebService-Plex-Collection]] | Collection CRUD and item management |
| [[WebService-Plex-MyPlex]] | plex.tv account, home users, watchlist |
| [[WebService-Plex-Client]] | Remote playback and navigation control |
| [[WebService-Plex-Alert]] | WebSocket notification listener (optional: AnyEvent) |
| [[WebService-Plex-DownloadQueue]] | Download queue management |
| [[WebService-Plex-PlayQueue]] | Play queue management |
| [[WebService-Plex-Photo]] | Photo library |
| [[WebService-Plex-Services]] | Media provider services |
| [[WebService-Plex-LiveTV]] | Live TV and DVR |

## Installation

```bash
cpanm WebService::Plex
```

Or from source:

```bash
perl Makefile.PL && make && make test && make install
```

## Testing

Unit tests (no server needed):

```bash
make test
```

Integration tests against a live Plex server:

```bash
perl tools/bootstrap-test-server.pl   # sets up Docker Plex + test media
make test_integration
```

## Notes

- All methods return decoded JSON as plain Perl data structures (hashrefs/arrayrefs).
- Methods croak on HTTP errors or JSON parse failures.
- The `token` parameter is optional when connecting to an unclaimed local server.
- `WebService::Plex::Alert` requires `AnyEvent` and `AnyEvent::WebSocket::Client` (optional dependencies).
