This repository is a [RepoQuest] tutorial developed by the [Cognitive Engineering Lab] at Brown University to help you learn about the async/await features in Rust. RepoQuest teaches you programming concepts interactively: you will work as a backend developer on a Github repository containing a small web app. RepoQuest will file issues that contain async-related challenges and background information, which you will resolve with pull requests. For more about RepoQuest, check out this 3-minute video overview:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=AW_U4WLZJLU" target="_blank">
 <img src="http://img.youtube.com/vi/AW_U4WLZJLU/maxresdefault.jpg" alt="Watch the video" height="300" />
</a>

This quest assumes you have a basic familiarity with Rust, at least up to [Chapter 12] of TRPL. You can see a preview of the tasks in the [issue list] for this repo. The chapters are:

1. Warmup
1. Async and Await
2. Joining Futures
3. Spawning Tasks
4. Message Passing
5. Waiting on Many Futures
6. Selecting Between Futures
7. Pinning Futures
8. Async Abstractions

To get started, follow these steps:
1. Install [RepoQuest]. (Don't forget to setup Github authentication as described in the RepoQuest README.)
2. Run `repo-quest` in your terminal.
3. When prompted, provide `cognitive-engineering-lab/rqst-async` as the quest source.
4. Follow the instructions in the CLI to proceed.

If you run into any issues, you can [post on our public Zulip][zulip] or [file an issue][rq-issues] on the repo-quest repository (not here).

[RepoQuest]: https://github.com/cognitive-engineering-lab/repo-quest
[issue list]: https://github.com/cognitive-engineering-lab/rqst-async/issues
[zulip]: https://cognitive-engineering-lab.zulipchat.com/#narrow/channel/453057-repo-quest
[rq-issues]: https://github.com/cognitive-engineering-lab/repo-quest
[Chapter 12]: https://doc.rust-lang.org/book/ch12-00-an-io-project.html
[Cognitive Engineering Lab]: https://cel.cs.brown.edu/