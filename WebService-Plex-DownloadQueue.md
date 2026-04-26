# NAME

WebService::Plex::DownloadQueue - Download queue management for Plex Media Server

# VERSION

0.01

# SYNOPSIS

    my $dq = $plex->download_queue;
    $dq->create(name => 'My Queue');
    $dq->items($queue_id);
    $dq->restart_item($queue_id, $item_id);

# DESCRIPTION

`WebService::Plex::DownloadQueue` provides a thin wrapper around the Plex
`/downloadQueue` API for creating and managing download queues and queue items.

# METHODS

## create(%params)

Creates a download queue.

## get($queue\_id)

Returns details for a download queue.

## add($queue\_id, %params)

Adds items to a download queue.

## items($queue\_id, %params)

Returns the items for a download queue.

## get\_item($queue\_id, $item\_id)

Returns a single download queue item.

## delete\_item($queue\_id, $item\_id)

Removes an item from a download queue.

## item\_media($queue\_id, $item\_id, %params)

Returns streaming media metadata for a queue item.

## item\_decision($queue\_id, $item\_id, %params)

Returns the decision document for a queue item.

## restart\_item($queue\_id, $item\_id)

Restarts a download queue item.
