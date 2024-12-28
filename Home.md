# Chord Client Wiki

## Paper

The Chord paper has two versions: <a href="http://www.cs.berkeley.edu/~istoica/papers/2003/chord-ton.pdf">Chord TON ver (2003)</a> and <a href="https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf">Chord SIGCOMM ver (2001)</a>, with only one repository: <a href="https://github.com/sit/dht">sit/dht: MIT Chord/DHash</a>.

Usually, the SIGCOMM version is simpler than the TON version, as the SIGCOMM paper is often an initial publication presented at a conference, while the TON paper usually provides a more comprehensive and detailed analysis.

However, in the Chord SIGCOMM paper, more details about optimizing the system, such as `find_predecessor` and `init_finger_table`, can be found.

Therefore, it might be helpful to read both of them.

## This project

We only implemented the TON version, the simpler one.

This is a reorganized work of <a href="https://github.com/chord-dht/chord-demo?tab=readme-ov-file">chord-dht/chord-demo</a> that I did with <a href="https://github.com/livefree965">@livefree965</a> and <a href="https://github.com/Amy0x90">@Amy0x90</a> for our <a href="https://www.chalmers.se/en/education/your-studies/find-course-and-programme-syllabi/course-syllabus/TDA596">Distributed Systems</a> course at Chalmers University of Technology.

The highlight of this project is the visual interface and <a href="https://github.com/chord-dht/chord-demo/blob/main/doc/successors_backups.md">backup mechanism</a>. And it separates the <a href="https://github.com/chord-dht/chord-backend">back end</a> from the <a href="https://github.com/chord-dht/chord-frontend">front end</a> and extracts the <a href="https://github.com/chord-dht/chord-core">core</a>.

## Meaning

When we talk about Chord, there are four other implementations that need to be mentioned: CAN, Tapestry, Pastry, and Kademlia. These solutions were proposed around 2000, and they have pros and cons in different situations.

In the end, it seems only Kademlia prevailed. Kademlia has better performance and now serves as the basic library for DHT used in P2P software, such as BitTorrent.

- <a href="https://ieeexplore.ieee.org/document/5779469">Comparing the performance and efficiency of two popular DHTs in interpersonal communication | IEEE Conference Publication | IEEE Xplore</a>
- <a href="https://pubs.aip.org/aip/acp/article-abstract/2129/1/020131/1007321/A-review-of-recent-advancement-in-Kademlia-and?redirectedFrom=fulltext">A review of recent advancement in Kademlia and Chord algorithm | AIP Conference Proceedings | AIP Publishing</a>

Thus, Chord has experienced an inevitable decline and now only serves as a study tool. It's also rare to see highly rated repositories on GitHub, just some toy projects (including this one, haha).

After I read the article <a href="https://www.emilsit.net/blog/2009/on-implementing-chord/">On implementing Chord · Thoughts on Systems</a>, which was written by the author of Chord. I found that there are many updates and optimizations for this project, like I have never thought of using Striped Transport Protocol (STP).

But I soon found that the optimizations would be endless. Whatever updates you make, you are amusing yourself. Chord is no longer popular. Maybe the focus should be more on the core logic of Chord rather than optimizations.

For enthusiasts and developers who are intrigued by the foundational logic of Chord, the core mechanics offer much to explore. Whether you're aiming to innovate or simply understand, feel free to fork the project!