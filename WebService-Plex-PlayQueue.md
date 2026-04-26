# NAME

WebService::Plex::PlayQueue - Plex play queue management

# VERSION

0.01

# SYNOPSIS

    my $pq = $plex->play_queue;
    $pq->create(type => 'video', uri => $uri);
    $pq->shuffle($id);
    $pq->remove_item($id, $item_id);

# DESCRIPTION

`WebService::Plex::PlayQueue` wraps the Plex `/playQueues` API to manage
play queue creation, updates, and queue item manipulation.
