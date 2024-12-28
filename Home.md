# Chord Client Wiki

## Paper

The Chord paper has two versions: [[Chord TON ver (2003)](http://www.cs.berkeley.edu/~istoica/papers/2003/chord-ton.pdf)](http://www.cs.berkeley.edu/~istoica/papers/2003/chord-ton.pdf) and [[Chord SIGCOMM ver (2001)](https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf)](https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf), with only one repository: [[sit/dht: MIT Chord/DHash](https://github.com/sit/dht)](https://github.com/sit/dht).

Usually, the SIGCOMM version is simpler than the TON version, as the SIGCOMM paper is often an initial publication presented at a conference, while the TON paper usually provides a more comprehensive and detailed analysis.

However, in the Chord SIGCOMM paper, more details about optimizing the system, such as `find_predecessor` and `init_finger_table`, can be found.

Therefore, it might be helpful to read both of them.

## This project

We only implemented the TON version, the simpler one.

This is a reorganized work of [[chord-dht/chord-demo](https://github.com/chord-dht/chord-demo?tab=readme-ov-file)](https://github.com/chord-dht/chord-demo?tab=readme-ov-file) that I did with [[@livefree965](https://github.com/livefree965)](https://github.com/livefree965) and [[@Amy0x90](https://github.com/Amy0x90)](https://github.com/Amy0x90) for our [[Distributed Systems](https://www.chalmers.se/en/education/your-studies/find-course-and-programme-syllabi/course-syllabus/TDA596)](https://www.chalmers.se/en/education/your-studies/find-course-and-programme-syllabi/course-syllabus/TDA596) course at Chalmers University of Technology.

The highlight of this project is the visual interface and [[backup mechanism](https://github.com/chord-dht/chord-demo/blob/main/doc/successors_backups.md)](https://github.com/chord-dht/chord-demo/blob/main/doc/successors_backups.md).

## Meaning

When we talk about Chord, there are four other implementations that need to be mentioned: CAN, Tapestry, Pastry, and Kademlia. These solutions were proposed around 2000, and they have pros and cons in different situations.

In the end, it seems only Kademlia prevailed. Kademlia has better performance and now serves as the basic library for DHT used in P2P software, such as BitTorrent.

- [[Comparing the performance and efficiency of two popular DHTs in interpersonal communication | IEEE Conference Publication | IEEE Xplore](https://ieeexplore.ieee.org/document/5779469)](https://ieeexplore.ieee.org/document/5779469)
- [[A review of recent advancement in Kademlia and Chord algorithm | AIP Conference Proceedings | AIP Publishing](https://pubs.aip.org/aip/acp/article-abstract/2129/1/020131/1007321/A-review-of-recent-advancement-in-Kademlia-and?redirectedFrom=fulltext)](https://pubs.aip.org/aip/acp/article-abstract/2129/1/020131/1007321/A-review-of-recent-advancement-in-Kademlia-and?redirectedFrom=fulltext)

Thus, Chord has experienced an inevitable decline and now only serves as a study tool. It's also rare to see highly rated repositories on GitHub, just some toy projects (including this one, haha).

After I read the article [[On implementing Chord · Thoughts on Systems](https://www.emilsit.net/blog/2009/on-implementing-chord/)](https://www.emilsit.net/blog/2009/on-implementing-chord/), which was written by the author of Chord. I found that there are many updates and optimizations for this project, like I have never thought of using Striped Transport Protocol (STP).

But I soon found that the optimizations would be endless. Whatever updates you make, you are amusing yourself. Chord is no longer popular. Maybe the focus should be more on the core logic of Chord rather than optimizations.

For enthusiasts and developers who are intrigued by the foundational logic of Chord, the core mechanics offer much to explore.  Whether you're aiming to innovate or simply understand, the invitation is open to fork the project and delve into its intricacies.