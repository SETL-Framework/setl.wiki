```mermaid
graph TD
    read[invoke `findAll` or `findBy`]  --> check_persistence

    check_persistence{persistReadData?}

    check_persistence -. false .-> load_disk[load from data storage]
    check_persistence -. true .-> check_flush{flushReadCache?}

    check_flush -. true .-> unpersist[unpersist last read cache]
    unpersist --> update_condition_hash[save request history]
    update_condition_hash --> update_read_cache[overwrite last read cache]
    update_read_cache --> persist[persist new read cache]
    persist --> read_cache

    check_flush -. false .-> check_condition_hash{same read request as last time?}

    check_condition_hash -. true .-> read_cache[return read cache]
    check_condition_hash -. false .-> unpersist

```