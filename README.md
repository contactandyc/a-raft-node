# a-raft-node

`a-raft-node` is the asynchronous orchestrator that turns the `a-raft` stack into a production-ready, non-blocking consensus server.

It acts as the glue layer, binding `a-raft-core` (the brain), `a-raft-storage` (the disk), and `a-raft-transport` (the network) together using the `libuv` event loop.

## Key Features
* **Fully Asynchronous:** 100% non-blocking. Disk flushes (`fsync`) and snapshot generation are offloaded to `libuv` background worker threads.
* **Backpressure Routing:** Network mailboxes are strictly capped. If the disk stalls or a peer falls behind, `a-raft-node` sheds load gracefully rather than exhausting heap memory.
* **Multi-Raft Ready:** A single `raft_server_t` instance multiplexes a single TCP port across multiple independent Raft groups.
* **Crash Resilient:** Seamlessly boots from purged WALs, recovers broken snapshot transfers, and heals network partitions autonomously.

## Integration
Implement the host state machine via the callback interface:
```c
int my_apply_cb(void* ctx, const raft_entry_t* entry, uint64_t current_term);
void my_read_cb(void* ctx, uint64_t read_seq);

raft_node_init(&node, &server, group_id, peers, num_peers, my_apply_cb, ...);
```
