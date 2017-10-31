The Quorum project is managed by [gitconsensus](https://github.com/tedivm/GitConsensus). What that means is each pull request gets voted on and with either get merged or closed without direct human intervention.

Votes are held by adding reactions to the top level comments in each pull request. There are three options for votes-

* 👍 is a vote for the pull request to be merged.
* 👎 is a vote to keep the pull request from being merged.
* 😕 is a neutral vote, which is only taken into account when seeing if quorum is met.

### Consensus Rules

The gitconsensus rules are stored in the project's [.gitconsensus.yaml](https://github.com/ScreepsQuorum/screeps-quorum/blob/master/.gitconsensus.yaml) file, which means they can also be changed by pull request. To make sure special attention is given to any PR that changes consensus rules the `consensus` label is added.
