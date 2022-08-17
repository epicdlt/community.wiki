## Thoughts

From the beginning, I wanted a lazy consistency type of system to allow for good performance. Prior research shows this would be similar to a [Quorom Consensus](https://efficientcodeblog.wordpress.com/2017/12/25/leaderless-replication-dynamo-style-quorum-consensus-eventual-consistency-high-availability-and-low-latency/). 

> if there are n replicas, every write must be confirmed by w nodes to be considered as successful, and we must query at least r nodes for each read. As long as w + r > n, we expect to get an up-to-date value when reading, because at least one of the r  nodes we are reading from must be up-to-date. 

Middle ground: `w = r = (n + 1) / 2`

So if we had say 25 nodes, writes would have to go to 13 nodes and reads would be from 13 nodes. 

Q: Should the client libraries do this or do the nodes pass it along?

Note: w+r doesn't HAVE to be > n, as long as [there are overlaps](https://timilearning.com/posts/ddia/part-two/chapter-5/#limitations-of-quorum-consistency). But I'd say we should at least get half + 1 successful writes.  

## Writes

Write to all nodes, confirm after `w` 200 responses. `w` should be n/2+1.

### Concurrent Writes

If two writes come in with the same nonce/[version](https://timilearning.com/posts/ddia/part-two/chapter-5/#limitations-of-quorum-consistency), we send out the write to all the nodes. Some number of them will reject it since they'd already have it, but I guess n/2+1 accept it, then all good. If not, throw it out and return an error. Client/user can try again if they get an error. Client should do another read to get latest version. 

Q: Should the client do the chain, ie: use the previous tx hash and sign it with the new one? The server don't need to do it I suppose? 

## Reads

If you want for sure consistency, ask n/2+1 nodes. If you don't need 100% up to date, ask any node.