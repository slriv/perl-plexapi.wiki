# NAME

WebService::Plex::PlayQueue - Plex play queue management

# VERSION

0.01

# SYNOPSIS

    my $pq = $plex->play_queue;
    my $queue = $pq->create(type => 'video', uri => $uri);
    $pq->shuffle($queue->{MediaContainer}{playQueueID});
    $pq->from_station_key($station_key);

# DESCRIPTION

`WebService::Plex::PlayQueue` wraps the Plex `/playQueues` API to manage
play queue creation, updates, and queue item manipulation.

# METHODS

## create(%params)

Creates a new play queue (`POST /playQueues`).

## get($id)

Returns a play queue by ID.

## refresh($id)

Re-fetches the play queue to pick up server-side changes (`GET /playQueues/$id`).

## items($id, %params)

Returns the items in a play queue.

## update($id, %params)

Updates play queue parameters.

## delete\_items($id, %params)

Removes items from a play queue by criteria.

## remove\_item($id, $play\_queue\_item\_id)

Removes a single item from the play queue.

## move\_item($id, $play\_queue\_item\_id, %params)

Moves a play queue item.

## clear($id)

Removes all items from the play queue (`DELETE /playQueues/$id/items`).

## reset($id, %params)

Resets the play queue.

## shuffle($id, %params)

Shuffles the play queue.

## unshuffle($id, %params)

Unshuffles the play queue.

## from\_station\_key($station\_key, %params)

Creates a play queue from a radio station key
(`POST /playQueues?isStation=1`).  The station key is obtained from
`$plex->audio->station($artist_key)`.
