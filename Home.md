**Feel free to edit the graph below with [Mermaid syntax](https://mermaidjs.github.io/).** Use [Live Editor](https://mermaidjs.github.io/mermaid-live-editor/) or [Hackmd](https://hackmd.io/-9DNiZ0NQECnfAvQ4TMgGg?both) to preview the rendering of the graph. Every once in a while, the repo maintainer will render the SVG for this graph into the repo's readme.

```mermaid
graph LR
    %%%%%%%%%%%%%%%%%%%%%%
    %% TASK DEFINITIONS %%
    %%%%%%%%%%%%%%%%%%%%%% 

    protocol-docs
    docs-website-aggregation
    gossip-refactor
    ssb-friends3
    same-as
    muxrpc-push-stream
    soft-edit-msg
    wiki-msg
    account-milestones
    offlog-online-authenticated-chat

    subgraph performance
        rust-ssb
        ssb-binary-database
        pull-drain-gently
        gently-build-flume-indexes
        lazy-indexes
        holding-tank-log
        replicate-close-friends-first
        gentle-flume-index-building
    end

    subgraph servers
        ssb-tunnel
        cjdns-nodejs-bindings
        multiserver-cjdns
        rooms
        ssb-dht-invites
        hyperswarm-usage
        dht-invites-in-production
        ssb-bluetooth
    end

    subgraph free listening
       private-block
       private-block-in-production
       auditable-user-invites
       ssb-lists
       ssb-lists-in-production
    end

    subgraph trust and safety
        blame-a-blob
        byte-count-per-feed
        storage-usage-stats
        hop-2-usernames
        publicWebHosting
        publicWebHosting-config-in-apps
        flag-a-msg
        delete-blob
        block-blob
        blob-management
        delete-blobs-of-user
        delete-feed-from-flume
        soft-delete-msg
        private-groups
    end

    %%%%%%%%%%%%%%%%%%%%%%%%
    %% STATUS DEFINITIONS %%
    %%%%%%%%%%%%%%%%%%%%%%%%
    %% To do:
    class rooms,gossip-refactor,ssb-lists-in-production,flag-a-msg,blame-a-blob,byte-count-per-feed,storage-usage-stats,hop-2-usernames,publicWebHosting-config-in-apps,blob-management,block-blob,delete-feed-from-flume,delete-blobs-of-user,soft-edit-msg,soft-delete-msg,wiki-msg,pull-drain-gently,gently-build-flume-indexes,lazy-indexes,replicate-close-friends-first,account-milestones,offlog-online-authenticated-chat,docs-website-aggregation,cjdns-nodejs-bindings,multiserver-cjdns,holding-tank-log,gentle-flume-index-building todo

    %% Work in progress:
    class ssb-tunnel,rust-ssb,same-as,muxrpc-push-stream,private-groups,private-block-in-production,auditable-user-invites,ssb-binary-database,hyperswarm-usage,dht-invites-in-production,ssb-bluetooth wip

    %% Done:
    class protocol-docs,ssb-friends3,private-block,ssb-lists,publicWebHosting,delete-blob,ssb-dht-invites done

    %%%%%%%%%%%%%%%%%%%%%%%
    %% ORDER CONSTRAINTS %%
    %%%%%%%%%%%%%%%%%%%%%%%

    protocol-docs --> rust-ssb
    protocol-docs --> docs-website-aggregation
    ssb-tunnel --> rooms
    ssb-friends3 --> same-as
    same-as --> account-milestones
    ssb-lists --> ssb-lists-in-production
    private-block --> private-block-in-production
    blame-a-blob --> byte-count-per-feed
    byte-count-per-feed --> storage-usage-stats
    publicWebHosting --> publicWebHosting-config-in-apps
    delete-blob --> blob-management
    block-blob --> blob-management
    blame-a-blob --> delete-blobs-of-user
    delete-blobs-of-user --> delete-feed-from-flume
    soft-edit-msg --> soft-delete-msg
    soft-edit-msg --> wiki-msg
    pull-drain-gently --> gently-build-flume-indexes
    gently-build-flume-indexes --> replicate-close-friends-first
    rooms --> offlog-online-authenticated-chat
    cjdns-nodejs-bindings --> multiserver-cjdns
    ssb-dht-invites --> dht-invites-in-production
    hyperswarm-usage --> dht-invites-in-production
    holding-tank-log --> gentle-flume-index-building
    pull-drain-gently --> gentle-flume-index-building

    %%%%%%%%%%%%
    %% Styles %%
    %%%%%%%%%%%%
    classDef cluster opacity:0.25;
    classDef todo fill:#fbb,stroke-width:0px;
    classDef wip fill:#ee7,stroke-width:0px;
    classDef done fill:#7e7,stroke-width:0px;
```